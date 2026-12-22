---
tags: cyberia, protocol, cybernomics, ethereum
alias: cx ethereum
crystal-type: pattern
crystal-domain: cyberia
---
# cx on ethereum

The contracts that publish the [century index](century-index.md). That page is the index. This page is how a deployment publishes it. Three contracts. Each leg points at a price source, and every price source has the same reading.

| contract | what it does |
|---|---|
| Oracle | Holds the copper and uranium prices. Someone writes today's price, then the index publishes. |
| Index | Holds the level. The weights and the death rule are fixed in the code. Each leg points at a price source. |
| Versions | Holds the address of the current version. A new lease names that address. A lease already signed does not read it. |

Pyth, Chainlink and the constant 1 are price sources like any other.

## scale and the day

A day is `block.timestamp / 86400`, UTC. A price is dollars per unit with 18 decimals, and it is greater than zero. The published level has 18 decimals and starts at 1 × 10¹⁸, one dollar. Between days the level is kept at 36 decimals. The published level is that value divided by 10¹⁸.

A print is fresh when its time falls on the same UTC day as the block. A stale print, a zero, or a price more than five times the previous close or less than one fifth of it, fails the whole call. Yesterday's price is not used in its place.

## a price source

```
latest() → (price, updatedAt)
```

`price` is dollars per unit at 18 decimals. `updatedAt` is the unix time of the print. Reading it changes nothing.

## Oracle

One contract, two legs. `set(uint8 leg, uint256 price)` takes no day. The day is `block.timestamp / 86400`, so the call can write only the current UTC day. Leg 0 is copper and leg 1 is uranium. Any other leg fails. The price is greater than zero and has 18 decimals. The caller holds the write right for that leg.

The contract stores, per leg, the price and the timestamp of the latest write. A second write on the same day replaces both. `latest()` returns that pair. A leg that has never been written returns a zero price, and `publish` then fails.

`set` does not move the index. A write after `publish` has already run still replaces the stored price, and the published day does not change, because the index has already stored its close and does not read the Oracle again that day.

There is no call that writes yesterday. A day the poster missed stays empty. The missed day of the index is closed by `repeat`, which reuses the previous close and does not read the Oracle. The price read that day starts on the day it is written. The missed days keep the old close.

### the write right

The constructor names the guardian and the first poster. They are different addresses, and neither is the zero address, or the constructor fails. The first poster holds the write right for both legs from deployment.

The right is per account and per leg. Any number of accounts may hold it. `maySet(account, leg)` returns whether that account holds it. `set` fails when the caller does not.

The guardian schedules `grant(account, leg)`. The call can be made 30 days later, and it expires 7 days after that. It gives that account the right to call `set` for that leg. A second schedule for the same account and leg replaces the first. The call fails if the account is the zero address or already holds the right. The guardian calls `revoke(account, leg)` and the right is removed in that transaction. A price already stored stays.

A grant or a revoke does not move the index, does not change a source, and does not write `Versions`. An account that holds a write right cannot schedule a grant, a revoke, or a source change. The guardian has no write right unless one has been granted.

Each of these calls writes one record: `Granted(account, leg)` or `Revoked(account, leg)`.

## sources

Each leg has one source. The source is named here, not left for the day of deployment. A feed id is fixed inside its source contract. Pointing a leg at a different source later is a change of source on this same index. It is not a new version.

| leg | the index reads | the number |
|---|---|---|
| BTC | Pyth `Crypto.BTC/USD`, id `0xe62df6c8b4a85fe1a67db44dc12de5db330f7ac66b72dc658afedf0f4a415b43` | dollars per bitcoin |
| ETH | Pyth `Crypto.ETH/USD`, id `0xff61491a931112ddf1bd8147cd1b641375f79f5825126d665480874634fd0ace` | dollars per ether |
| GOLD | Pyth `Metal.XAU/USD`, id `0x765d2ba906dbc32ca17cc11f5310a89e9ee1f6420508c63861f2f8ba4ee34bb2` | dollars per troy ounce |
| CNY | Pyth `FX.USD/CNH`, id `0xeef52e09c878ad41f6a81803e3640fe04dceea727de894edd4ea117e2e332e66` | the feed is yuan per dollar. the source inverts it. the index receives dollars per yuan |
| USD | the constant | 1 dollar |
| OIL | Pyth `Commodities.Index.BRENT/USD`, id `0xf33ce961935076ef4dc98be75cf2126046eac1bffdcd7a0fa05ccf18b746fda6` | dollars per barrel |
| CU | the Oracle | dollars per metric tonne. metals.io quotes xCu in dollars per kilogram, and the program multiplies by 1,000 |
| U3O8 | the Oracle | dollars per pound, the metals.io uranium spot |

Eight source contracts. The index stores one address per leg and does not store a feed id. Each contract has the same `latest()`.

| leg | contract | constructed with |
|---|---|---|
| BTC, ETH, GOLD, OIL | PythSource, one contract per leg | Pyth `0x4305FB66699C3B2702D4d05CF36551390A4c69C6`, and that leg's feed id |
| CNY | PythInverse | the same Pyth address, and the USD/CNH feed id |
| USD | Constant | nothing |
| CU, U3O8 | the one Oracle | the poster |

PythSource reads `getPriceUnsafe(feedId)`. The price is greater than zero. The exponent is from −18 to 0. The returned price is that integer times 10 to the power of `18 + exponent`, which is dollars per unit at 18 decimals. `updatedAt` is the feed's publish time. The confidence interval is not read.

PythInverse does the same read. That number is yuan per dollar. It returns 10³⁶ divided by it, integer division, which is dollars per yuan at 18 decimals, and the same publish time.

Constant returns 1 × 10¹⁸ and `block.timestamp`.

`publish(bytes[] updateData)` updates Pyth when `updateData` is not empty. It reads the fee with `getUpdateFee(updateData)` and calls `updatePriceFeeds` on the Pyth address above, forwarding at least that fee. It then reads `latest()` on each living leg. A Pyth print is fresh when its publish time is the current UTC day. An empty `updateData` is a valid call when the five feeds are already fresh. Chainlink is not used.

## the program that writes the Oracle

One Rust binary, `oracle`, in this repository. It is not the reconstruction that builds the chart. It reads the two metals.io prices and writes them to this Oracle. The index does not call Etherlink or RedStone. The only arithmetic is the copper unit conversion and the scale to 18 decimals.

Once a day it reads both prices and calls `set` for the current UTC day.

| leg | argument of `set` | what is read | unit written |
|---|---|---|---|
| CU | 0 | the xCu price on metals.io, dollars per kilogram | that price times 1,000, dollars per metric tonne |
| U3O8 | 1 | the uranium spot on metals.io, published at `https://price.uranium.io/`, dollars per pound | the same number, dollars per pound |

The uranium number is the spot per pound, not the xU3O8 token price. The day written on chain is the current UTC day, which `set` takes from the block.

The scale keeps the digits as written, up to 18 places after the point, and drops the rest. It does not round. A uranium spot of 90.4057 becomes 90.4057 × 10¹⁸. A copper quote of 13.90 dollars per kilogram becomes 13,900 × 10¹⁸. A zero or a negative value fails that leg, and the program writes neither leg. If a price cannot be read, the program writes nothing, and `publish` then fails.

The program does not write a day that has passed, and it does not call `publish`. The Oracle address and the endpoint come from the run. The daily run calls this program, then `publish` with the five Pyth updates.

## Index

The constructor takes the parameters of the calculation — the eight weights, the window, the death line and the jump bound, as the [century index](century-index.md) lists them — the address of the previous index, and eight price sources. The first deployment passes the zero address as the previous index. The weights must sum to 10,000 or the constructor fails. After that nobody can change a parameter. There is no call for it.

For each leg the contract stores the last 365 closes, their sum, how many closes are in the window, the previous mean, the highest mean, the previous close, and whether the leg is alive. It also stores the level, the 36-decimal level, and the last day published.

### publish

Anyone can call `publish(bytes[] updateData)`. The order is fixed.

1. Apply the Pyth update when `updateData` is not empty, as the sources section says.
2. Fail unless today is the base day, or exactly one day after the last published day.
3. Read every living leg. Each read must be fresh, and inside the five-times bound against the previous close. A dead leg is not read.
4. On the base day, store the closes, set each mean and each highest mean to that close, set the level to 1 × 10¹⁸, and stop. There is no return to apply.
5. On later days, update the window, take the step from the definition, then apply death.

The window holds the closes since the base day, at most 365. The mean is the sum divided by the count.

    factor = Σ weight × mean / previous mean  /  Σ weight, over living legs
    wide = wide × factor / 10¹⁸
    level = wide / 10¹⁸

Death is applied after the step, for each living leg. If the new mean is above the highest mean, the highest mean becomes the new mean. If `mean × 10,000 < highest × 1,000`, the leg dies. From the next day its weight is out of the sum. A mean of exactly one tenth of the highest mean does not die. The call fails if every leg is dead.

A second publication on the same day fails. A publication that skips a day fails and reports the last published day. No call spreads today's return across a gap.

### a missed day

`repeat()` publishes exactly one missed day, and only when today is at least two days ahead of the last published day. Anyone can call it. The close it uses is the previous close. It records which day was repeated. It does not read the sources. Catching up to yesterday is a series of these calls. Today is always `publish`.

### changing a source

Changing a source does not change the version. The index address stays. `Versions` is not written. A lease that names this index keeps naming it. A new version is a new index contract, and it is deployed only for a new weight, a new window, a new death line, a new jump bound, or a new base level.

The guardian schedules `setSource(leg, source)`. The call can be made 30 days later, and it expires 7 days after that. It replaces one of the eight source addresses. The new contract has the same `latest()` reading. Weights, the window, the death line, the jump bound, the level, the means, the highest means, and the address `Versions` returns do not change. It does not rewrite a published day or a death. The poster of the Oracle cannot schedule it.

### a print outside the bound

A real move larger than five times also fails the day. The guardian schedules `allow(leg)`, waits one day, and the next publication may take one print of that leg outside the bound. That publication uses the permission up. Later days are bound again.

### a new set of weights

A new weight, window, death line, jump bound, or base level is a new index. A new source is not. The constructor is given the address of the index it follows. On its first day `publish` does not start at one dollar. It copies the previous level. For each leg with the same name it copies the previous mean, the highest mean, and whether the leg is alive. The copied mean is used as both the current mean and the previous mean, so that day applies no return and the level does not move. The closes read that day start the new window. The next day the step uses the new weights.

A leg that was dead stays dead.

### records

Each call writes one record: `Published(day, level)`, `Death(leg, day, highest, mean)`, `Repeated(day)`, `SourceSet(leg, source)`, or `Allowed(leg)`.

### reading

`latest()` returns the day and the level. `leg(i)` returns the mean, the highest mean, whether the leg is alive, the source address and the weight. A lease reads `latest()`. It does not call `publish`.

## Versions

It holds one address, the current version. `cx.cyberia.eth` points here and keeps pointing here.

`setCurrent(index)` waits 30 days. The new address must name the current version as its previous index, so Versions can only move from one index to the index that follows it. A lease writes the index address into itself at signing and does not read Versions again. Moving a signed lease is an amendment signed by both parties, on a day when both levels are the ones the amendment uses.

## parameters

The parameters of the calculation are on the [century index](century-index.md) page and are fixed in each index. These are the parameters of the deployment around it. The waits are fixed in the code of the contract that holds them. The last row is a setting of the daily run and is in no contract.

| parameter | value | where |
|---|---|---|
| source change | waits 30 days, then expires after 7 | Index, `setSource` |
| a print outside the bound | waits 1 day, used up by one publication | Index, `allow` |
| grant of a write right | waits 30 days, then expires after 7 | Oracle, `grant` |
| revoke of a write right | immediate | Oracle, `revoke` |
| new version | waits 30 days | Versions, `setCurrent` |
| fresh print | the same UTC day as the block | every source |
| gas ceiling | 5 gwei base fee | the daily run |

The daily run writes the Oracle, then calls `publish`. While the base fee is above the gas ceiling it waits. If the day ends before the fee comes down, the day is missed and is published the next day by `repeat`.

## deploy record

On the day of deployment, a page in this repository records:

- the versions address, the index address, the oracle address, and each source address
- the value of every parameter of the index and of the deployment
- the guardian address and the first poster, who holds the write right for both legs
- the transaction of the first publication, whose level is 1 × 10¹⁸

The implementation is Solidity, tested with Forge. These tests pass before that page is written:

- the constructor fails when the weights do not sum to 10,000
- the first day stores the level 1 × 10¹⁸ and does not apply a return
- a day whose means did not change leaves the level on the same digit
- a living leg whose mean doubles moves the level by that leg's weight divided by the living weight
- a leg that doubles and then halves does not put the level back where it was
- a mean below one tenth of its highest mean dies after that day's return, and a later recovery does not move the level
- a mean of exactly one tenth of its highest mean stays alive
- `set` fails for any day other than the current UTC day, and a missed day stays empty
- `set(0)` and `set(1)` are copper and uranium, and any other leg fails
- `set` fails for an account that does not hold the write right for that leg
- `grant` before 30 days fails, and after it the account can `set` that leg
- `revoke` removes the right in that transaction, and the stored price stays
- `grant` does not change the address `Versions` returns
- PythInverse of 7.2 × 10¹⁸ yuan per dollar returns 10³⁶ divided by that number
- the oracle program writes a uranium spot of 90.4057 as 90.4057 × 10¹⁸, and a copper quote of 13.90 dollars per kilogram as 13,900 × 10¹⁸, dropping any further digit
- `publish` fails when the oracle has no print today, when a print is beyond five times, and when it is called twice in a day
- `setSource` does not change the address `Versions` returns
- `repeat` fails when called for the current day
- a source change before 30 days fails
- the first day of a following index copies the previous level and does not move it
