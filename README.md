# Minimum wages and grocery prices in Malaysia's poorer and richer districts

**Status:** design only. No data downloaded, no estimates.

## Question
Did grocery prices rise more in poorer districts than in richer districts of the same state after the minimum wage rose from RM1,500 to RM1,700?

This is an evaluation of one policy's price effect. It does not judge the policy's overall welfare effect.

## Policy timing
| Date | Event |
|---|---|
| October 2024 | Increase announced in Budget 2025 |
| February 2025 | Applies to employers with 5+ workers and to professional activities |
| August 2025 | Applies to all employers |

## Data (planned)
- PriceCatcher (OpenDOSM, CC BY 4.0): daily prices by item and premise
- DOSM median household income by administrative district, 2024

## Specification
Monthly log price of item *i* at premise *p* in district *d*, state *s*, month *t*:

    ln P_ipt = a_pi + g_ist + sum over k of b_k * (Low_d * 1[t = k]) + e_ipt

- `a_pi`: premise-by-item fixed effects
- `g_ist`: item-by-state-by-month fixed effects
- `Low_d`: district is below its state's median district income in 2024
- Reference month: September 2024
- Standard errors clustered by district

## What would make b_k causal
Without the wage increase, prices in poorer and richer districts of the same state would have moved in parallel. This cannot be proved.

National inflation, and state-level shocks to a given item, are absorbed by `g_ist`. Inflation that differs between poorer and richer districts **within** a state is not.

## Threats and checks
| Threat | Check |
|---|---|
| Districts already trending apart | Plot pre-announcement coefficients and test how large a violation would overturn the result |
| Earlier minimum wage phase-in (2022-2023) | Start the main pre-period in mid-2023, after verifying phase-in dates |
| Cash transfers (STR, SARA) raising demand more in poorer districts | Date each payment round; compare SARA-eligible with ineligible items (spillovers remain) |
| Fuel subsidy changes passing through more in remote districts | Compare rural with rural; test whether the gap varies with distance from supply hubs |
| Sales tax changes | Drop affected items |
| Price ceilings, including festive controls | Keep an item-by-month list of controls; exclude from the main sample and use as a diagnostic |
| Shops entering or leaving the data | Balanced premise-item panel as a robustness check |
| Low power | Compute the minimum detectable effect from pre-period data before looking at post-period prices |

## Limits
- If cash transfers rose in the same months and places as the wage floor, this design may not separate the two. The result would then be descriptive.
- District income is a proxy for exposure, not the share of workers below RM1,700.
- The estimate is a relative effect. It does not measure how much the minimum wage raised prices nationally.

## Author
Amir Azlan ([LinkedIn](https://www.linkedin.com/in/amirazln/))
