---
tags: cyberia, protocol, cybernomics
alias: century index, rent index, land rent index, LRI, cyberia index, rent indexation, value preservation index, century annex, rent annex
crystal-type: pattern
crystal-domain: cyberia
---
# century index

CX is the unit a long lease is written in. The lease owes a number of CX. That number does not change. This page says what one CX is worth in dollars. The contracts that publish the number are [specs/eth.md](eth.md).

## definition

The index is one formula and a short list of parameters. The formula is below. The parameters are in the next section, and every number the formula uses is one of them.

Eight legs, the weights in the basket table. One step each UTC day. The base day of the first deployment is the day it first publishes. On that day one CX is the base level, one dollar. An index deployed to follow another copies the previous level on its first day and applies no return.

Each leg's price for the step is the mean of its daily closes, up to the last `window` of them. Until that many closes exist, the mean is of the closes it has. A following index begins with the closes copied from the index it follows.

Over the legs still alive at the start of the day:

    level(t) = level(t−1) × Σ weight × mean(t) / mean(t−1)  /  Σ weight

Divide by the sum of the living weights. The weight in that sum is the basis-point weight from the basket. One CX holds `weight / Σ weight × level / mean` of each living leg, over the same sum of living weights the step divides by. Before a death that sum is 10,000. The amounts held change every day. The weights do not.

A leg leaves on the day after its mean is strictly below the `death line`. A mean equal to the line stays. Its weight stays with the legs that remain. It does not come back. The day it crosses the line still counts. A later recovery does not.

A close outside the `jump bound` against the previous close is rejected. The day does not publish. `publish` does not fill a missing print with yesterday's price. The day stays unpublished. `repeat` may later close a missed day — that one, or a day whose markets were shut — with the previous close of each living leg. It does not read the sources. A price written on a later day starts on that day. The integer form of the step is in [specs/eth.md](eth.md).

The invoice is the rent in CX converted at the published level of that day. Anything written in the payment currency is a separate clause.

## parameters

The parameters of the calculation. They are set when an index is deployed, and nobody can change them afterwards. A different value of any of them is a different index at a different address, the same as a different set of weights. A lease names the address and does not follow a later deployment.

| parameter | value | what it sets |
|---|---|---|
| weights | the basket table, 10,000 in all | the share of each leg in the daily step |
| base level | 1 dollar on the first deployment; a following index copies the previous level | the level on the base day |
| step | one UTC day | how often the level moves |
| window | 365 closes | how many daily closes make the mean of a leg |
| death line | one tenth of the highest mean | where a leg leaves the index |
| jump bound | five times up, one fifth down | the largest move of one close against the previous close that is accepted |

The waits that govern a deployment — how long a change of source, a grant of a write right, or a new version waits — are parameters of the contracts, in [specs/eth.md](eth.md). The two periods a lease uses are here.

| period | value | what it sets |
|---|---|---|
| dead source | 30 days without a print | when a price source is replaced |
| recomputation | 30 days from the invoice | how long the tenant may recompute it |

## basket

Weights are in basis points. 10,000 is the whole index. The contract reads the price in the "read" column. A tenant who checks an invoice uses the "check" column. If the two disagree, the check wins. The feed ids, the eight source contracts, and the program that writes the Oracle are in [specs/eth.md](eth.md).

| leg | weight | unit | read | check |
|---|---|---|---|---|
| BTC | 2000 | bitcoin | Pyth BTC/USD | the same feed, then CME CF BRR |
| ETH | 1500 | ether | Pyth ETH/USD | the same feed, then CME CF ETHUSD_RR |
| GOLD | 1500 | troy ounce | Pyth XAU/USD | the same feed, then the LBMA afternoon price, then COMEX |
| CNY | 1500 | dollars per offshore yuan | Pyth USD/CNH, inverted | the inverted feed, then WM/Refinitiv |
| USD | 1500 | dollar | the constant 1 | — |
| OIL | 500 | barrel | Pyth Brent index | the same feed |
| CU | 1000 | tonne | Oracle, the metals.io xCu quote, dollars per kilogram times 1,000 | the same quote |
| U3O8 | 500 | pound | Oracle, the metals.io uranium spot, dollars per pound | the same quote |

A source that goes the `dead source` period without a print is dead.

A dead source is replaced by `setSource`, in order: the next price in its check column, then a successor named by a regulator, then an equivalent price from an independent expert, then a source that returns the last close. A source that returns the last close does not settle an invoice. `publish` does not itself carry a missing print. Replacing a source does not change a weight, and it does not change the version. The index address stays. The call is in [specs/eth.md](eth.md).

## lease

The lease states the yearly rent in CX, the index address, the level on the day of signing, the weights and the parameters of that index, and the currency the rent is paid in.

The tenant may recompute any invoice from the check prices within the `recomputation` period. The recomputation wins, and a wrong invoice is paid back. The published level is what people read. It loses to that recomputation when they differ.

The rent and the index address stay the same through assignment, a sublease, succession and renewal.

Where the law requires the local currency, the invoice converts at that currency's official rate on the invoice date. In Indonesia that rate is JISDOR and the currency is the rupiah (UU 7/2011).

Worked invoice. Rent of $100,000 a year, signed when the level is $1.25, is 80,000 CX a year. A year later the level is $1.356291 and JISDOR is 19,000:

1. 80,000 × 1.356291 = $108,503.28
2. × 19,000 = Rp 2,061,562,320

## publication

The deployment publishes one number a day at the address named in the lease. `cx.cyberia.eth` points at Versions, which a new lease reads to find the current version. A lease already signed does not read Versions.

## the week

The index has one number for every UTC day. One or two of the seven are not a fresh reading: they carry the previous close of every leg.

GOLD and CNY are read from market-hours feeds, whose schedules are given in New York time. Both are shut from friday 17:00 New York; the offshore yuan reopens sunday 17:00 and gold sunday 18:00; both are shut on 25 december and 1 january, and gold on good friday. In UTC the boundary moves with US daylight time: shut from friday 22:00 and open again sunday 22:00 and 23:00 under EST, friday 21:00 and sunday 21:00 and 22:00 under EDT. A print counts only on its own UTC day, so saturday has no print of those two legs and cannot publish. Sunday has one only in its last hours, and a publication after 23:00 UTC has one in either part of the year.

So the regular week is five or six published days and two or one repeated ones, and a market holiday on a weekday is one more repeated day. Saturday always carries friday's close. Sunday carries it too, unless the publication of that day falls after 23:00 UTC. This is not an incident; it is what a closed market has always meant for a daily index, and the level a tenant reads says so. The calls that close those days are in [specs/eth.md](eth.md).
