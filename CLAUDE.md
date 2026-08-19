# NBO Data Analysis  Project Context

Working context for the Next Best Offer analysis work, Assurant Connected Living, Phase 1.

---

## What this project is

We are building a **Next Best Offer recommendation system** for Assurant's Connected Living business line, Home Solution first (Lowe's and real estate channel), Mobile later. Phase 1 runs Aug 10 to Oct 18, 2026.

**Role:** Jaiyesh Chahar, AI Research Scientist, Zensar, embedded in Assurant's AI Innovation Lab. Senior delivery accountability for the model design.

### The six Phase 1 components

| Component | Type | Owner |
|---|---|---|
| Persona knowledge graph and segmentation | Data engineering, built from EASI | Apurva / Sakshi |
| Customer profile matching | Identity resolution | Data engineering |
| **Lifetime Value** | Aggregation, not a trained model | **Us** |
| **Propensity (retention risk)** | Trained model, eventually | **Us** |
| **Affinity / product fit** | Not yet designed | **Us** |
| **Cross-sell recommendation engine** | Combines the above | **Us** |

Out of scope for Phase 1: the conversational agent, Level AI integration, portfolio optimisation, and any learning or feedback loop.

---

## ★ What we are doing right now, and what we are NOT doing

**The current deliverable is exploratory analysis, not a model.**

Three analyses were requested, in these words:

1. From the **customer data**, tell us what our customer behaviour is
2. From the **claims data**, tell us what our service behaviour is
3. From the **demographic data**, the distribution of different personas, including job relocation

The reasoning given: *"Given this data, tell me what story you can tell. Once you can tell a story based on the data, you will naturally have an idea how to design the final model."*

**So: do not build predictive models yet.** Describe the data, find the patterns, produce the story. Model design follows from the findings, not before them.

Detailed task list is in `EDA_TASKS.md`. Meeting records are in `transcripts/`.

---

## ★ The single most important instruction: do not try to join claims to customers

There is **no shared key** between the claims extract and the customer (AFX) data. This has been checked against both dictionaries and confirmed by the technical lead.

Attempts to build that mapping have been explicitly ruled out: *"you are wasting all the time on just doing all this mapping."*

**The approach instead is aggregation to geography.**

- Customer behaviour comes from the customer data, aggregated to zip or state
- Service behaviour comes from the claims data, aggregated to zip or state
- The two are joined **on geography**, never row to row

If you find yourself writing a join between a claim row and a customer row, stop.

---

## Reference documents on the server

Read these before writing any code. Two of them are the data team's own work and may already answer questions in Phase 0.

| Document | What it is |
|---|---|
| **AFX data verification report**, by the data engineer | Their own profiling of the customer extract. **Read this first.** It may already carry row counts, fill rates and known issues, in which case do not redo that work, just verify a sample of it and cite theirs |
| **Claims data dictionary**, by the data engineer | The official claims schema, 145 columns, with source tables, code values and a documented list of defects in the extract query |
| AFX data dictionary | Customer schema |
| EASI data dictionary | Geodemographic schema, file layout, ZIP+4 crosswalk fields |
| ZIP+4 persona knowledge graph notes | How archetypes and segments are defined |
| `reference_data/zip_code_report.xlsx` | From the persona team. Per 5-digit zip: ZIP+4 area count, total households and population, and the **dominant** persona and segment with share percentages. 39,612 zips. Carries the top persona only, not the full mix |
| `reference_data/Persona_Distribution_Report.xlsx` | National rollup from the persona team. Use as the benchmark for comparing our footprint against the country |
| `transcripts/` | Meeting records. The 18 August one is the most important, it is where the grain and the deliverable changed |

Where the verification report and this file disagree about the data, **the verification report wins** and flag the difference.

## The data

### 1. Claims extract (`claims_results.csv`)

**Not yet on the server. Expected shortly.**

- **3,024 rows, 145 columns.** One row per claim
- Scoped to dealer codes HWSLC, HWBP, HWBPB
- Product sales dated 2020-01-01 onward
- Sources: `DW_ELITA_US` (claims), `DW_DYNAMIC_FULFILLMENT` (vendor tickets, `DF_` prefix), `DW_HOME_WARRANTY` SMARTSTREAM (cancelled cheques), `DW_DA_STAGING` (appointment stats)
- Column prefixes: `MASTER_CERT_` policy level, `CERT_` coverage line, `CLAIM_` claim, `DF_` fulfilment vendor, `AP_` accounts payable, `KPI_` calculated metric, `_XCD` coded value, `_UTC` UTC variant

### 2. Customer data (AFX, `DW_HOME_WARRANTY`)

**On the server.**

- Salesforce-derived. `AFX_ACCOUNT` is the customer entity, roughly 24.9K rows
- `AFX_INSURANCE_POLICY` is the contract, roughly 5.5K history rows
- Account types are `PA_HomeWarrantyBuyer` and `Seller`. `DATE_OF_CLOSING_C` is a real estate closing date, so this is the **real estate closing channel**
- Geography is **5-digit zip and state only**. Street address is masked

### 3. EASI geodemographic data plus the ZIP+4 persona knowledge graph

**On the server.** Layout:

```
easi/
  ZIP4_25_DATA_A2.CSV .. E2.CSV   <- the five ZIP+4 level files, ~41.8M rows each
  National Files/                  <- ZIP+4 to Block Group crosswalk, carries Avg Delivery Count
  Regional Files/                  <- the same crosswalk split ten ways by first ZIP digit
  D1 Dems/CSV/                     <- demographics 2025, ~2,135 columns, 8 geography levels
  D2 Cex/CSV/2025/ and /2030/      <- consumer expenditure, includes insurance spend
  D3 RetProfOth/CSV/               <- retail, EASI profiles, quality of life, CPI
  D4 Naics/CSV/                    <- employment
  D5 Dems2020/, D6 Dems2030/       <- base and forecast demographics
```

**The five `ZIP4_25_DATA_*` files are the source the persona knowledge graph was built from.** Anything the graph derives can be recomputed from them, including a segmentation that excludes race and age.

| File | Carries |
|---|---|
| A | Identity, population, household basics, income, rent, home value, vehicles |
| B | Race buckets, education, employment, ownership |
| C | Age buckets, household composition |
| D | Financial assets, contributions, tuition |
| E | **Insurance, mortgage, travel, funeral, lifestyle spend** |

File E carries homeowners insurance spend, which is the closest thing in the whole dataset to willingness to buy a protection product.

**The crosswalk in `National Files/` carries `Avg Delivery Count` per ZIP+4.** That is the household weight for any rollup. Fields are ZIP Code, Plus4, Carrier Route, State, EASIBLOCK, Lat, Long, Avg Delivery Count.

**★ Read every zip code as a string, never as a number.** Zip codes beginning with zero cover all of New England, New Jersey and Puerto Rico. Anything that infers types will read `02134` as the integer `2134`, and it will do it silently. That breaks the AFX to EASI join, drops those states from any geography count, and produces a plausible looking but wrong answer. Force the dtype on read, on both sides, every time. Same applies to the ZIP+4 field.

**Rolling ZIP+4 up to 5-digit zip is a string truncation, not a join.** The 5-digit zip is the first five characters. Block codes (`EASIBLOCK`) are only needed for joining to Census Block Group demographics, which is a different operation.

**The persona graph** assigns each ZIP+4 one of 50 named archetypes or `A99 Atypical`. National benchmarks from the delivered report: Atypical 7.09%, owner-dominated areas 73.44%, renter 19.47%, white-dominated 81.78%. **These are the national baseline to compare our customer footprint against.**

---

## ★ Traps, read before touching any of it

### Claims

**Certificate attributes repeat on every claim row.** `product_sales_date`, `MASTER_CERT_GROSS_POLICY_PRICE`, `CERT_GROSS_POLICY_PRICE` and `CANCELLATION_DATE` appear once per claim, not once per certificate. A certificate with seven claims contributes its price seven times. **Deduplicate to one row per `CERT_NUMBER` before counting or summing anything at certificate level.**

**`KNOWN_NOT_PAID_CLAIM_FLAG` is not a refusal flag.** The dictionary states it is a hardcoded list of exactly four claim numbers, patched into the source query by hand after a cheque incident. It will not pick up any other unpaid claim. **Do not use it as a denial signal.** Use `CLAIM_NEW_CLAIM_STATUS = D`.

**A cancelled claim is not a cancelled policy.** `CLAIM_NEW_CLAIM_STATUS = CN`, `CLAIM_STATUS_DETAILED = cancelled` and `REASON_CLOSED_CODE = NOACTAC` all describe a claim ending. Policy cancellation lives only in `CANCELLATION_DATE`, and that is at **master certificate** level.

**`CANCELLATION_CODE` decodes as** TX = Transfer, NP = Non-Payment, CS = Cancel-Sold. Transfer and Cancel-Sold are not customers choosing to leave. Non-payment is involuntary. Splitting cancellations by this code is the highest-value single output in the analysis.

**`CLAIM_COMPLAINT` and `CLAIM_FRAUDULENT` are encrypted binary.** They are unreadable. Note that in any writeup rather than silently dropping them, because they are the only fields where a customer directly expresses dissatisfaction.

**`GROSS_CLAIMS_PAID_AMOUNT_RAW` and `GROSS_CLAIMS_PAID_AMOUNT` are the same calculation.** RAW preserves NULL, the other coalesces NULL to 0. They are not two different amounts.

**`KPI_TIME_TO_RESOLVE_INHOME_DAY_DIFF` can be negative**, by the dictionary's own admission. Check before using it.

**`CERT_LOSS_DATE` and `CLAIM_LOSS_DATE` come from different tables** and are expected to agree but not constrained to. Spot check.

**All `KPI_` columns are derived, not source data.** They are calculated in the extract query.

**`BI_CREATED_DATE` is the query execution timestamp**, constant across all rows. It is not a row-level load date.

### Customer / AFX

**`AFX_APPLICATION` CSV exports have column-shift errors** caused by embedded JSON columns. Do not trust a naive CSV parse of that table.

**`AFX_LOGIN_HISTORY` is agent and portal activity, not customer activity.** `AFX_USER` links to `AFX_CONTACT`, which is the agent side. It is not a customer engagement signal.

**`AFX_PAYMENT` is roughly 8.2K rows against roughly 24.9K accounts.** Fewer payments than accounts, so this is point-of-sale payment capture, not a recurring billing log. Do not expect a payment failure history.

**Label leakage fields**, for whenever modelling does start: `CANCELLATION_DATE`, `CANCELLATION_CODE`, `CERT_STATUS_CODE`, `MASTER_CERT_STATUS_CODE`, `AFX_INSURANCE_POLICY.STATUS` / `SUB_STATUS` / `IS_ACTIVE`, `PLAN_CANCELED_DATE`.

### EASI and the persona knowledge graph

**Grain mismatch.** The knowledge graph is ZIP+4. Customer data is 5-digit zip. One 5-digit zip contains hundreds of ZIP+4s with different archetypes. **You cannot assign a customer an archetype.** The only usable artefact is a **persona mix per 5-digit zip**: the share of that zip's ZIP+4s in each archetype, weighted by household or delivery count, not by ZIP+4 count.

**An archetype is not a cluster.** It is an exact four-part tuple: dominant age band, dominant race, dominant family type, and owner versus renter. The 50 most common national tuples were given names. Everything else is `A99 Atypical`. No model is involved.

**Race is a dimension of every archetype**, and 88% of the named population is white. American Indian and two-or-more-races areas can never match a named tuple and are structurally always Atypical.

**★ Do not produce any customer-facing or offer-influencing output keyed on race or age.** We hold neither attribute about any actual customer, so using them would mean inferring a protected characteristic from a postcode and acting on it. The persona definition is under review with the team that owns it. Where persona analysis is needed, **produce two versions: one using the archetypes as they exist, and one using only tenure, income, home value, home age and insurance spend.** The second is the one likely to survive.

**Missing values become zero during classification** in the knowledge graph. An area with missing insurance data classifies identically to one with genuinely zero spend. Zero aggregate insurance spend is flagged `data_quality = 'contaminated'`. Check the contaminated share before building on those fields.

**The graph does not fully reconcile on rerun.** Only archetype assignment is guaranteed current. Segment and concept relationships can retain stale state from earlier configurations.

---

## Product data, and what it means for affinity

AFX carries a product layer that has not been used yet. It matters because the affinity component needs it and because part of it is closer to offer-response data than anything we thought existed.

| Field | Table | What it is |
|---|---|---|
| `PRODUCT_NAME`, `PRODUCT_ID` | `AFX_INSURANCE_POLICY` | The plan held |
| `BUNDLE_CODE_C` | `AFX_INSURANCE_POLICY` | Bundle. The dictionary's example value is `HWBP`, which is also one of the three dealer codes in the claims extract |
| `ADDONS_CODE_C` | `AFX_INSURANCE_POLICY` | Add-on coverages actually purchased |
| `ELITA_BUNDLE_SKU_C` | `AFX_INSURANCE_POLICY` and `AFX_QUOTE` | SKU |
| `BASE_PLAN_PRICE_C` | `AFX_APPLICATION` | Base price before add-ons, so add-on revenue is derivable |
| `OPTOUTAC_C` | `AFX_APPLICATION` | **Customer was offered AC coverage and declined it** |
| `OPTOUTAPPL_C` | `AFX_APPLICATION` | **Customer was offered appliance coverage and declined it** |
| `ADDONSCODE_C`, `BUNDLECODE_C`, `LINE_ITEM_COUNT` | `AFX_QUOTE` | What was quoted, roughly 7K rows |

Two consequences.

**The opt-out flags are recorded declined offers.** The standing position has been that no offer and response data exists anywhere, which makes offer-acceptance propensity unbuildable. That is not true for these two coverages. Treat them as a genuine, if narrow, response signal.

**Quote against policy is a funnel.** Roughly 7K quotes produce roughly 5.5K policies. Comparing `ADDONSCODE_C` on the quote against `ADDONS_CODE_C` on the resulting policy shows which add-ons were dropped between being offered and being bought. That is attach rate, and it is the natural training signal for affinity.

Neither of these needs the claims extract or the persona graph.

## ★ The boundary between propensity and affinity, do not blur it

The product fields above, especially the opt-out flags, are interesting enough that a reader can easily start building the wrong model. So, explicitly:

| | Propensity | Affinity |
|---|---|---|
| Question | Will this customer leave | What should we offer them |
| Target | Cancellation | Which product they take |
| Evidence | Cancellation history, tenure, service experience | Add-on attach, opt-outs, quote to policy funnel, product mix by area |

**Propensity is the tendency to leave. That is the model.** It is confirmed, it is unchanged across every meeting, and nothing in the product data alters it.

**The opt-out flags and the quote funnel are affinity evidence, not propensity evidence.** Report them in the exploratory work, because attach rate with a real denominator is genuinely useful and nobody has looked at it. But they do not make offer-acceptance propensity buildable, for four reasons worth stating so the question does not get reopened:

- They cover exactly two coverages, AC and appliance, not a product catalogue
- They are captured once at initial purchase, with no ongoing offers
- They record a closing agent's offer at a property sale, not a targeted recommendation from any engine of ours
- Everyone was presumably shown the same options, so there is no variation in *what was offered* to learn from

So: describe them in the analysis, use them for affinity, and keep the propensity target as cancellation.

## Working conventions

- **Plain technical English.** No jargon for its own sake. Define any term the first time it is used
- **No em dashes anywhere**
- **Explain logic in words and column names, not SQL**, in any document meant for people
- Outputs go to a technical review audience (AI lab lead, delivery lead) and sometimes to a non-technical business owner. Business-facing material carries no algorithm names, no variable names, no code
- **Distinguish clearly between** what the data shows, what we decided, and what someone else must confirm. Never present the third as the first
- Every number in a deliverable should be traceable to a query that produced it
- When something is missing, design a workaround and state the assumption. Do not simply declare a blocker
- **Do not overcomplicate.** If a component duplicates another, cut it

---

## Milestones

| Sprint | Dates | Gate | Deliverable |
|---|---|---|---|
| 1 | Aug 10 to 23 | M1 | Data review and model design agreed |
| 2 | Aug 24 to Sep 6 | M2 | Persona and segmentation demo |
| 3 | Sep 7 to 20 | M3 | Profile matching, LTV and propensity demo |
| 4 | Sep 21 to Oct 4 | M4 | Affinity and cross-sell recommendation demo |
| Final | Oct 5 to 18 | T3 | Pre-production readiness |

The first trained model is not required until the end of week 6, at M3. The current two weeks are analysis.

---

## Things already settled, do not re-litigate

1. **Propensity means retention risk**, the likelihood a policy ends before its term is up. Confirmed directly by the technical lead: *"do they have a tendency to leave? From, for example, that you see they cancelled the service, we have all this cancellation history."* Restated on 18 August in the same terms. **The model predicts leaving, not buying.**
2. **Lifetime value is historical arithmetic**, premium collected minus claims paid, and at the current stage it is a **regional average**, not a per-customer figure.
3. **EASI and the persona graph do not feed LTV or propensity.** They enter at the recommendation layer only.
4. **Serving and deployment are owned elsewhere.** Kubernetes, Helm, CI/CD, registry, all handled by the platform team. Not our concern.
5. **There is no live business KPI in Phase 1.** No offer acceptance data exists, so all evaluation is offline and backtested.

---

## Open questions owned by other people

| Question | Owner |
|---|---|
| Whether race and age remain in the persona definition | Persona team, under discussion |
| Whether the knowledge graph may use any customer data, or EASI only | Persona team |
| Full business meaning of every `CANCELLATION_CODE` value beyond TX, NP, CS | Claims data owner |
| Whether the claims extract is the full history or a sample | Data engineering |

Flag these when they block something. Do not guess an answer and build on it silently.
