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
| Oracle | Holds the copper and uranium prices. An account with the write right writes today's price, then the index publishes. |
| Index | Holds the level. The weights, the window, the death line and the jump bound are fixed at construction. Each leg points at a price source. |
| Versions | Holds the address of the current version. A new lease names that address. A lease already signed does not read it. |

Pyth and the constant 1 are price sources like any other. Copper and uranium are read through the Oracle.

One guardian address is passed to all three constructors. It is the only account that schedules a change or revokes a write right.

## scale and the day

A day is `block.timestamp / 86400`, UTC. A price is dollars per unit with 18 decimals, and it is greater than zero. The published level has 18 decimals. On the base day of the first deployment the 36-decimal level is 1 × 10³⁶ and the published level is 1 × 10¹⁸, one dollar. After that the contract keeps the 36-decimal level. The published level is that value divided by 10¹⁸, integer division.

A print is fresh when its time falls on the same UTC day as the block. A stale print or a zero fails `publish`. `publish` does not put yesterday's price in its place. A missed day is closed later by `repeat`, which copies the previous close into that day.

The jump bound is two integers fixed at construction, `jumpUp` and `jumpDown`. This deployment uses 5 and 5. A close fails the day when `close > previousClose × jumpUp` or `close × jumpDown < previousClose`. The base day of the first deployment has no previous close, and the bound is not applied. Every later day has one, including the first day of a following index.

## a price source

```
latest() → (price, updatedAt)
```

`price` is dollars per unit at 18 decimals. `updatedAt` is the unix time of the print. Reading it changes nothing.

## Oracle

One contract, two legs. `latest(uint8 leg) → (price, updatedAt)` reads that leg. `set(uint8 leg, uint256 price)` takes no day. The day is `block.timestamp / 86400`, so the call can write only the current UTC day. Leg 0 is copper and leg 1 is uranium. Any other leg fails. The price is greater than zero and has 18 decimals. The caller holds the write right for that leg.

The contract stores, per leg, the price and the timestamp of the latest write. A second write on the same day replaces both. A leg that has never been written returns a zero price, and `publish` then fails.

`set` does not move the index. A write after `publish` has already run still replaces the stored price, and the published day does not change, because the index has already stored its close and does not read the Oracle again that day.

There is no call that writes yesterday. A day the poster missed stays empty. The missed day of the index is closed by `repeat`, which reuses the previous close and does not read the Oracle. The price read on a later day starts on the day it is written. The missed days keep the old close.

### the write right

The constructor names the guardian and the first poster. They are different addresses, and neither is the zero address, or the constructor fails. The first poster holds the write right for both legs from deployment.

The right is per account and per leg. Any number of accounts may hold it. `maySet(account, leg)` returns whether that account holds it. `set` fails when the caller does not.

The guardian schedules `scheduleGrant(account, leg)`. Anyone may call `grant()` 30 days later, and the scheduled grant expires 7 days after that. It gives that account the right to call `set` for that leg. A second schedule for the same account and leg replaces the first. The guardian may `cancelGrant(account, leg)` before it is made. The call fails if the account is the zero address or already holds the right. The guardian calls `revoke(account, leg)` and the right is removed in that call. A price already stored stays.

A grant or a revoke does not move the index, does not change a source, and does not write `Versions`. An account that holds a write right cannot schedule a grant, a revoke, or a source change. The guardian has no write right unless one has been granted.

`grant` writes `Granted(account, leg)`. `revoke` writes `Revoked(account, leg)`.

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
| CU | the Oracle, leg 0, through an OracleLeg | dollars per metric tonne. metals.io quotes xCu in dollars per kilogram, and the program multiplies by 1,000 |
| U3O8 | the Oracle, leg 1, through an OracleLeg | dollars per pound, the metals.io uranium spot |

Eight source contracts. The index stores one address per leg and does not store a feed id. Each contract has the same `latest()` with no arguments.

| leg | contract | constructed with |
|---|---|---|
| BTC, ETH, GOLD, OIL | PythSource, one contract per leg | Pyth `0x4305FB66699C3B2702D4d05CF36551390A4c69C6`, and that leg's feed id |
| CNY | PythInverse | the same Pyth address, and the USD/CNH feed id |
| USD | Constant | nothing |
| CU | OracleLeg | the Oracle address, leg 0 |
| U3O8 | OracleLeg | the Oracle address, leg 1 |

The Oracle itself is constructed with the guardian and the first poster. An OracleLeg only reads. `OracleLeg.latest()` returns `Oracle.latest(leg)`.

PythSource reads `getPriceUnsafe(feedId)`. The price is greater than zero. The exponent is from −18 to 0, and any other exponent fails the read. The returned price is that integer times 10 to the power of `18 + exponent`, which is dollars per unit at 18 decimals. `updatedAt` is the feed's publish time. The confidence interval is not read.

PythInverse does the same read. That number is yuan per dollar. It returns 10³⁶ divided by it, integer division, which is dollars per yuan at 18 decimals, and the same publish time.

Constant returns 1 × 10¹⁸ and `block.timestamp`.

`publish(bytes[] updateData)` updates Pyth when `updateData` is not empty. It reads the fee with `getUpdateFee(updateData)` and calls `updatePriceFeeds` on the Pyth address above. The call carries at least that fee. Any surplus is refunded to the caller. A short payment reverts. It then reads `latest()` on each living leg. A Pyth print is fresh when its publish time is the current UTC day. An empty `updateData` is a valid call when the five feeds are already fresh.

## the program that writes the Oracle

One Rust binary, `oracle`, in this repository. It is not the reconstruction that builds the chart. It reads the two metals.io prices and writes them to this Oracle. The index does not call Etherlink or RedStone. The only arithmetic is the copper unit conversion and the scale to 18 decimals.

Once a day it reads both prices and calls `set` for the current UTC day.

Each read is one JSON object, `{"price":"<decimal>","updatedAt":<unix seconds>}`. `price` is a positive decimal. `updatedAt` must fall on the current UTC day. Any other body, a zero, a negative, or a timestamp on another day fails that leg, and the program writes neither leg. If a response cannot be read, the program writes nothing, and `publish` then fails.

| leg | argument of `set` | what `price` is | unit written |
|---|---|---|---|
| CU | 0 | the xCu quote on metals.io, dollars per kilogram | that price times 1,000, dollars per metric tonne |
| U3O8 | 1 | the uranium spot on metals.io, the per-pound figure published at `https://price.uranium.io/`, not the xU3O8 token | the same number, dollars per pound |

metals.io does not publish the HTTP path of either quote. The path is not invented here. The program takes the two URLs as configuration of the run, and the deploy record writes them down. The parser above is the whole of the read.

The scale keeps the digits of `price` as written, up to 18 places after the point, and drops the rest. It does not round. The copper multiplication by 1,000 happens after that. A uranium spot of 90.4057 becomes 90.4057 × 10¹⁸. A copper quote of 13.90 dollars per kilogram becomes 13,900 × 10¹⁸.

The day written on chain is the current UTC day, which `set` takes from the block. The program does not write a day that has passed, and it does not call `publish`. The Oracle address and the endpoint come from the run. The daily run calls this program, then `publish` with the five Pyth updates.

## Index

The constructor takes the eight weights, the window, the death line, `jumpUp`, `jumpDown`, the address of the previous index, the guardian, and eight price sources. The first deployment passes the zero address as the previous index. The weights must sum to 10,000 or the constructor fails. The death line is an integer count of basis points of the highest mean. This deployment passes 1,000, which is one tenth. `jumpUp` and `jumpDown` are the integers in the scale section. This deployment passes 5 and 5. The window is a count of closes. This deployment passes 365. After construction nobody can change one of these. There is no call for it.

For each leg the contract stores the last `window` closes, their sum, how many closes are in the window, the previous mean, the highest mean, the previous close, and whether the leg is alive. It also stores the 36-decimal level, the published level, and the last day published.

`previous()` returns the previous index. `day()` returns the last published day. `closes(leg)` returns the closes in the window, oldest first. `sum(leg)` and `count(leg)` return the sum of those closes and how many are in the window. `previousMean(leg)` and `previousClose(leg)` return those two stored numbers. `wide()` returns the 36-decimal level. A following index's constructor reads all of them, and the mean, the highest mean and the alive bit from `leg(i)`. Reading changes nothing.

The mean of a leg is the sum of the closes in its window divided by the count, integer division.

### publish

Anyone can call `publish(bytes[] updateData)`. The order is fixed.

1. Apply the Pyth update when `updateData` is not empty, as the sources section says. Refund any surplus.
2. On the first deployment, fail unless today is the base day, or exactly one day after the last published day. On a following index, the base day is the one stored at construction, and the same one-day rule applies after that.
3. Read every living leg. Each read must be fresh. Where a previous close exists, the close must sit inside the jump bound. A print outside the bound is accepted only when `allow` for that leg is ready, and that acceptance uses the permission up. A dead leg is not read. The base day of the first deployment skips the bound.
4. On the base day of the first deployment, store the closes, set each mean, each previous mean, each highest mean and each previous close to that close, set the 36-decimal level to 1 × 10³⁶, set the published level to 1 × 10¹⁸, and stop. There is no return and no death.
5. On the base day of a following index, roll the copied window with today's closes, set the previous mean of each leg to the mean just computed, then take the step. The step is a ratio of 1 × 10¹⁸, and the level does not move. Then apply death.
6. On later days, roll the window, take the step, then apply death.

Rolling the window appends the close. While the count is below `window`, the count grows by one. Once the window is full, the oldest close leaves the sum and the count stays. The new mean is the new sum divided by the count.

The step, over legs alive at the start of the call, integer division at each slash:

    term = weight × mean × 10¹⁸ / previousMean
    ratio = Σ term / Σ weight
    wide = wide × ratio / 10¹⁸
    level = wide / 10¹⁸

A day whose means did not change has `term = weight × 10¹⁸` for every leg, so `ratio` is 10¹⁸ and the 36-decimal level is unchanged.

Death runs after the step, for each leg that was alive at the start. If the new mean is above the highest mean, the highest mean becomes the new mean. If `mean × 10,000 < highest × deathLine`, the leg dies. From the next day its weight is out of the sum. A mean that makes the two sides equal stays alive. The call reverts, and writes nothing, if every leg is dead.

A second publication on the same day fails. A publication that skips a day fails and reports the last published day. No call spreads today's return across a gap.

`publish` writes `Published(day, level)`, and one `Death(leg, day, highest, mean)` for each leg that dies in the call.

### a missed day

`repeat()` publishes exactly one missed day, and only when today is at least two days ahead of the last published day. Anyone can call it. It does not read the sources, it does not update Pyth, and it does not use or spend an `allow`.

For each leg alive at the start, the close is the previous close. The call then rolls the window, takes the step, and applies death, as a later day of `publish` does. The day it stores is the last published day plus one, not today. It writes `Repeated(day)`, and a `Death` record for each leg that dies.

Catching up to yesterday is a series of these calls. Today is always `publish`. Most of this catching up is the weekend, in the week section below. Once the window is full the carried close only replaces the oldest one, so the mean moves only when a different close leaves the window. While the count is still below `window` — the first 365 days of a deployment — the carried close is appended and the count grows, so the new mean is (sum + close) / (count + 1) and moves unless the carried close already equals the mean. A `repeat` in that first year therefore moves the means and the level like any other day.

### changing a source

Changing a source does not change the version. The index address stays. `Versions` is not written. A lease that names this index keeps naming it. A new version is a new index contract, and it is deployed only for a new weight, a new window, a new death line, a new jump bound, or a new base level.

The guardian schedules `scheduleSetSource(leg, source)`. Anyone may call `setSource()` 30 days later, and the scheduled change expires 7 days after that. The guardian may `cancelSetSource(leg)` before it is made. It replaces one of the eight source addresses. The new contract has the same `latest()` reading. Weights, the window, the death line, the jump bound, the level, the means, the highest means, and the address `Versions` returns do not change. It does not rewrite a published day or a death. An account that holds only a write right cannot schedule it.

The call writes `SourceSet(leg, source)`.

### a print outside the bound

A close outside the jump bound fails `publish`. The guardian schedules `scheduleAllow(leg)`. One day later, the next `publish` that accepts a print of that leg outside the bound may do so, once, and that acceptance clears the permission. A `publish` whose print is inside the bound leaves the permission in place. `repeat` leaves it in place. The print that failed is not stored. The permission applies to a later close, measured against the previous close then on record.

The acceptance writes `Allowed(leg)`.

### a new set of weights

A new weight, window, death line, jump bound, or base level is a new index. A new source is not. The constructor is given the address of the index it follows. `previous()` returns that address.

At construction the following index copies, for each leg, the previous index's closes, sum, count, previous mean, highest mean, previous close, and alive bit. If its window is shorter than the number of closes it copies, it keeps the newest closes that fit and recomputes the sum and the count. If its window is longer, it keeps every copied close and the count stays short until later days fill it. It copies the 36-decimal level and the published level. It also reads `previous().day()`, which must be the day before the current day or the constructor fails, and stores that day plus one — the current day — as its own base day. The base day does not move afterwards: no call reads `previous()` again.

Its first `publish` is that stored base day. On that first day the window copied above is rolled with the new closes, the previous mean is set to the mean just computed, and the step leaves the level where it was. The next day is an ordinary step from that mean. A leg that was dead stays dead and is not read.

The previous index is caught up, by `repeat` and then `publish`, before the follower is constructed — not after, and the constructor enforces it rather than leaving it to the deployer: a previous index whose `day()` is not yesterday fails the deployment. `publish` on the previous index is permissionless, and no call moves the follower's base day once it is stored, so a publication on the previous index on or after that day orphans the follower: the state copied at construction is short of a day, nothing reverts it, and the follower's first `publish` can never run, because the day it waits for has passed. The answer is a new follower, constructed against the day the previous index has reached.

### reading

`latest()` returns the day and the published level. `leg(i)` returns the mean, the highest mean, whether the leg is alive, the source address and the weight. The rest of the stored state a following index's constructor copies — `closes(leg)`, `sum(leg)`, `count(leg)`, `previousMean(leg)`, `previousClose(leg)` and `wide()` — is read by the calls named in the Index section above. A lease reads `latest()`. It does not call `publish`.

## Versions

It holds one address, the current version. The constructor sets that address to the first index, with no wait. `cx.cyberia.eth` points here and keeps pointing here.

The guardian schedules `scheduleSetCurrent(index)`. Anyone may call `setCurrent()` 30 days later, and the scheduled change expires 7 days after that. The guardian may `cancelSetCurrent()` before it is made. The new index's `previous()` must be the current version, and its `day()` must already be set. Versions can only move from one index to the index that follows it. A lease writes the index address into itself at signing and does not read Versions again. Moving a signed lease is an amendment signed by both parties, on a day when both levels are the ones the amendment uses.

## parameters

The parameters of the calculation are on the [century index](century-index.md) page and are fixed in each index. These are the parameters of the deployment around it. The waits are fixed in the code of the contract that holds them. The last row is a setting of the daily run and is in no contract.

| parameter | value | where |
|---|---|---|
| source change | waits 30 days, then expires after 7 | Index, `scheduleSetSource` then `setSource` |
| a print outside the bound | waits 1 day, used by the next `publish` that accepts one such print | Index, `scheduleAllow` |
| grant of a write right | waits 30 days, then expires after 7 | Oracle, `scheduleGrant` then `grant` |
| revoke of a write right | immediate | Oracle, `revoke` |
| new version | waits 30 days, then expires after 7 | Versions, `scheduleSetCurrent` then `setCurrent` |
| fresh print | the same UTC day as the block | every source, and `publish` |
| gas ceiling | 5 gwei base fee | the daily run |

The daily run writes the Oracle, then calls `publish`. While the base fee is above the gas ceiling it waits. If the day ends before the fee comes down, that day is missed and is published the next day by `repeat`.

## the week

`Metal.XAU/USD` and `FX.USD/CNH` are market-hours feeds. Their Hermes schedules are `America/New_York;0000-1700&1800-2400,0000-1700&1800-2400,0000-1700&1800-2400,0000-1700&1800-2400,0000-1700,C,1800-2400` for gold and `America/New_York;O,O,O,O,0000-1700,C,1700-2400` for the yuan, both with 25 december and 1 january closed and gold with good friday. In New York time, which is what those schedules are given in: both are shut from friday 17:00, the yuan reopens sunday 17:00 and gold sunday 18:00. The UTC boundary therefore moves with US daylight time — under EST both are shut from friday 22:00 and the two reopen sunday 22:00 and 23:00, under EDT from friday 21:00 and sunday 21:00 and 22:00. A print is fresh only on its own UTC day, so on saturday those two legs cannot be fresh and `publish` reverts. On sunday a run after 23:00 UTC finds both open in either part of the year.

The missed day is therefore the regular week, not an outage. Saturday is always a `repeat` day; sunday is a `publish` day when the run sits after 23:00 UTC and a `repeat` day when it does not. A market holiday on a weekday is one more `repeat` day.

- A saturday run neither publishes nor repeats. Two legs cannot be fresh, so `publish` reverts; and `repeat` refuses a day while today is only one day ahead of the last published day, which on saturday it is. Its Oracle write is spent, because `repeat` does not read the Oracle.
- The sunday run calls `repeat` for saturday first, then `publish` for sunday with that day's Pyth updates in `updateData`. The order is forced: on sunday today is two days ahead of friday, so `repeat` is open and `publish` would revert; once saturday is closed sunday is exactly one day after the last published day and `publish` is open. A sunday run before 23:00 UTC closes saturday and leaves sunday missed.
- The monday run calls `repeat` for every day still missing, then `publish` for monday. When the sunday run published sunday, nothing is missing and monday is a plain `publish`. When it ran too early, sunday is missing and one `repeat` closes it. When no run reached the chain over the weekend, saturday and sunday are missing and two do.

`repeat` carries the previous close of every living leg, BTC and ETH among them, because it reads no source at all. That is the carry a closed market has always made, and the index page states it as the shape of the week.

## deploy record

On the day of deployment, a page in this repository records:

- the versions address, the index address, the oracle address, and each source address
- the two quote URLs the oracle program reads
- the value of every parameter of the index and of the deployment
- the guardian address and the first poster, who holds the write right for both legs
- the transaction of the first publication, whose published level is 1 × 10¹⁸ and whose 36-decimal level is 1 × 10³⁶

The implementation is Solidity, tested with Forge. The oracle program is Rust, in this repository. These tests pass before that page is written:

- the constructor fails when the weights do not sum to 10,000
- the first day stores the published level 1 × 10¹⁸ and the 36-decimal level 1 × 10³⁶, and does not apply a return or the jump bound
- a day whose means did not change leaves the 36-decimal level unchanged, because `ratio` is 10¹⁸
- a living leg whose mean doubles moves the level by that leg's weight divided by the living weight
- a leg that doubles and then halves does not put the level back where it was
- a mean that makes `mean × 10,000 < highest × deathLine` dies after that day's return, and a later recovery does not move the level
- a mean that makes the two sides equal stays alive
- `set` fails for any day other than the current UTC day, and a missed day stays empty
- `set(0)` and `set(1)` are copper and uranium, and any other leg fails
- `set` fails for an account that does not hold the write right for that leg
- `grant` before 30 days fails, and after it the account can `set` that leg
- `revoke` removes the right in that call, and the stored price stays
- `grant` does not change the address `Versions` returns
- `OracleLeg.latest()` returns `Oracle.latest` of its leg
- PythInverse of 7.2 × 10¹⁸ yuan per dollar returns 10³⁶ divided by that number
- a Pyth exponent outside −18 to 0 fails the read
- the oracle program writes a uranium spot of 90.4057 as 90.4057 × 10¹⁸, and a copper quote of 13.90 dollars per kilogram as 13,900 × 10¹⁸, dropping any further digit
- the oracle program writes nothing when `updatedAt` is not the current UTC day
- `publish` fails when the oracle has no print today, when a print is outside the jump bound, and when it is called twice in a day
- `setSource` does not change the address `Versions` returns
- `repeat` writes the previous close into the window, runs the step and death, and fails when called for the current day
- `repeat` does not spend an `allow`
- a `repeat` for saturday leaves every leg in the state a `publish` of saturday at friday's closes would, and the `publish` after it stores the day after saturday
- monday's `publish` stores the day after sunday whether the weekend was closed by two `repeat` calls or by a `repeat` for saturday and a `publish` for sunday
- a source change before 30 days fails
- `setCurrent` fails unless the new index's `previous()` is the current version and its `day()` is set
- a following index's constructor fails when `previous().day()` is not the day before the current day, and its base day does not move when the previous index publishes again
- the first day of a following index copies the window and the level, applies no return, and the next day's step uses the mean stored on that first day
