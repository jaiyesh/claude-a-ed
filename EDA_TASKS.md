# EDA Tasks

**Deliverable:** one document answering "what story does this data tell", covering customer behaviour, service behaviour, and persona distribution.
**Window:** two weeks.
**Not in scope:** building predictive models. See `CLAUDE.md`.

Tasks are phased by data availability. Phases 0 to 3 can start now. Phases 4 and 5 wait for the claims extract.

Each task states the question and what the answer decides. If an answer makes a later task pointless, say so and skip it rather than running it anyway.

---

# Phase 0: is this data usable

Run first. Fast, and several outcomes change the rest of the plan.

### T0.0 Read the data team's own reports first
The AFX verification report and the claims data dictionary are on the server and were written by the data engineer. **They may already answer most of T0.1 and T0.2.** Read them, take what they give, verify a sample rather than recomputing everything, and cite theirs. Redoing work somebody has already done is the fastest way to lose a week.

### T0.1 Shape of everything
Row counts, column counts and date ranges for every table received. For AFX: accounts, policies, applications, quotes, payments. For EASI: how many ZIP+4 rows, how many distinct 5-digit zips.

**Force zip codes to string on read.** See the trap in `CLAUDE.md`. If `02134` becomes `2134` anywhere, every count below is wrong and nothing will error.

### T0.2 Fill rates
Percentage non-null for every column you intend to use. Do this before building anything on a column. A column that is 90% null is not a feature, it is a footnote.

### T0.3 ★ How concentrated is our geography
**Confirm zip is a string with leading zeros intact before running this.** A silent integer cast drops every New England and New Jersey zip and the answer will still look reasonable.

Count distinct 5-digit zips where we have customers. Then the cumulative share of customers in the top 10, 50, 200 and 500 zips.

**Decides the unit of analysis for the entire project.** If customers spread thinly across thousands of zips, then zip-level anything will be noise and the unit becomes state or metro area. Say which it is before anyone builds on zip.

### T0.4 ★ Does the customer data carry term, expiry and renewal
Check `AFX_INSURANCE_POLICY` for `POLICY_TERMIN_MONTHS_C`, `EXPIRATION_DATE`, `POLICY_TERM` and `IS_RENEWED_POLICY`. Report existence and fill rate for each.

**Decides three things at once.** Whether contract term is a known fact or an assumption, whether policy expiry is real or inferred, and whether **non-renewal is observable at all**. Non-renewal is very likely the dominant way customers leave a low-value annual product, and so far we have had no way to see it.

### T0.5 Population overlap sanity check
The claims extract covers dealer codes HWSLC, HWBP and HWBPB. The customer data is the real estate closing channel. **Are these the same book of business?** Compare state and zip distributions once both are in hand. If they barely overlap, any geography-level comparison between them has to be restricted to the intersection, and that needs saying loudly.

---

# Phase 1: customer behaviour

Answers "what do our customers do". Uses the customer data only.

### T1.1 Who and how many
Distinct accounts, policies and applications. Policies per account, and the distribution. **Does one customer typically hold one policy or several?**

### T1.2 Term distribution
If T0.4 found term, what is the mix. The business expectation is that most are one year, some three, maximum five. Verify rather than assume.

### T1.3 ★ Tenure and the survival curve
Time from `EFFECTIVE_DATE` to cancellation, or to today for active policies. Then **cancellation rate by month since effective date.**

Plot it. This is the single most presentable output in the whole exercise and it needs nothing but the customer data. Expect a spike in the first month, a quiet middle, and a rise near the term boundary.

### T1.4 ★ Cancellation reasons
Value counts on the cancellation reason code. Known values are TX Transfer, NP Non-Payment, CS Cancel-Sold.

**The number that matters is what share is none of those**, because that is voluntary churn and it is the only population a retention model can act on. Report all four groups as shares of total cancellations and as shares of the whole book.

If voluntary churn turns out to be a small slice of an already small book, that changes Phase 1 scope and should be raised the same day it is found.

### T1.5 Does cancellation cluster at term boundaries
Overlay cancellation timing against policy term. If cancellations bunch at expiry, non-renewal is the dominant exit and mid-term cancellation is the minority case, which inverts what a future model should target.

### T1.6 Do whole accounts cancel or individual policies
For accounts holding more than one policy, do they end together or one at a time. Answerable without the claims data, and it decides whether the customer entity is the account or the individual policy.

### T1.7 Renewal behaviour
If `IS_RENEWED_POLICY` is populated: renewal rate, and whether a renewal creates a new policy record or updates the existing one. Decides whether renewal history is reconstructable.

### T1.8 Payment method mix
Card versus ACH from `AFX_PAYMENT`, and payments per account. One payment per account confirms point-of-sale capture and no recurring billing signal.

### T1.9 Everything above, by state and by zip
At whichever geography T0.3 said is viable. This table is what Phase 3 and Phase 5 join to.

---

# Phase 2: persona and demographic distribution

Uses EASI and the persona knowledge graph.

### T2.1 ★ The zip-level rollup

**Partly delivered already.** `reference_data/zip_code_report.xlsx` from the persona team carries, for each of 39,612 zips: `zip4_area_count`, `total_households_hh25`, `total_population_pop25`, `avg_households_per_zip4`, and the **dominant** persona and segment with their counts and share percentages. Source is `ZIP4_25_DATA_A2.CSV`.

So the ZIP+4 counts and household weights exist. Use them. What that file does not carry is the **full** persona mix, only the top one, and none of the economic or property measures.

Remaining work, all from the raw files on the server:

1. Join the five `ZIP4_25_DATA_A2..E2` files on ZIP+4 and roll the measures in T2.5 up to 5-digit zip, weighted by households.
2. If the persona team's ZIP+4 to archetype file becomes available, produce the full mix per zip as **counts, not percentages**, so it can be re-aggregated to metro or state later. Treat as a bonus, not a dependency, since the archetype definitions are being rebuilt.

Rolling ZIP+4 to zip is a string truncation, not a join. Block codes are not needed for it.

### T2.1a ★ Two checks on the delivered file, run these before using it

**Check the zero-household rows.** The first row of `ZIP5_Overview` is zip 50391: 9,985 ZIP+4 areas, zero households, zero population, and `YoungFamilyOwner` at 100 percent. That is the missing-becomes-zero artefact documented in the knowledge graph notes, where every area lacking data classifies identically. Count how many zips look like this and exclude them, or every zip-level average is contaminated.

**Check the dominant share distribution.** `dominant_persona_share_pct` runs as low as 13 percent in the sample rows. Where the top persona covers 13 percent of a zip's ZIP+4 areas, calling it "the persona of that zip" is meaningless.

Report the distribution of that column, and specifically **what share of the zips where we have customers has a dominant share above 40 percent.** That number decides whether dominant persona is usable as a label at all, or whether we need the full mix before persona analysis means anything.

**A pattern to expect.** Several zips in the sample show Atypical at 96 to 99 percent with segment "Solo Owner, Other Race", and they are 785xx and 786xx, the Rio Grande Valley. Hispanic is not a race candidate in the graph's six-way argmax, so heavily Hispanic areas fall to `other_race` and then to Atypical. If our footprint includes south Texas, the graph cannot describe those customers. Quantify it rather than describing it.

### T2.2 Coverage in our footprint
What share of the zips where we have customers has knowledge graph coverage at all. And what share of our customers' ZIP+4s land in `A99 Atypical`, against the national rate of roughly 7.6%.

**If our areas are far more Atypical than the country, the graph does not describe our customers** and the persona layer adds little. Worth knowing early.

### T2.3 ★ Is our book demographically distinctive
Compare the persona mix of our customer zips against the national mix.

**If they look the same, persona has no discriminating power for us** and the persona layer is decorative. If our customers concentrate into a handful of segments, that is a real finding and it is what justifies the recommendation layer existing.

### T2.4 The non-demographic view
Repeat T2.1 and T2.3 using only **tenure, income tier, wealth tier, home value, home age and insurance spend**, with no age and no race.

See the compliance note in `CLAUDE.md`. This version is the one most likely to survive review, so build it alongside the archetype version rather than after it.

### T2.5 Insurance spend and home attributes by zip
Homeowners insurance spend, home value, owner occupancy share and household size from EASI at zip level. Check the `contaminated` flag share before trusting the insurance spend figures.

These are the variables most directly relevant to a home warranty product and none is a protected characteristic.

### T2.6 Job relocation distribution
Requested specifically by the technical lead. Report what the data supports, and say plainly if it is thin.

---

# Phase 3: customer against persona

Both datasets are available now, so this can be done before claims arrives.

### T3.1 ★ Does cancellation vary by persona
Cancellation rate per zip from Phase 1, joined to persona mix from Phase 2. Compare across dominant segments.

**This tests an assumption nobody has checked.** The working position has been that persona does not belong in a retention model. If cancellation genuinely varies by segment, that position is wrong and should change.

### T3.2 Does area insurance spend track our penetration
Customers per zip, or per household in that zip, against the area insurance spend index.

**If high-spend areas are underpenetrated, that is a target list**, and it is the most business-legible output EASI can produce. Directly useful to the cross-sell work later.

### T3.3 Owner and renter share against where we sell
Sanity check. We sell home warranties, so heavy presence in renter-dominated areas would need explaining.

### T3.4 Income and home value against tenure length
Do customers in higher value or higher income areas stay longer. Feeds the value half of the eventual recommendation logic.

---

# Phase 3B: product and affinity

Uses AFX only. Available now, and it feeds the affinity component directly.

### T3B.1 What products do we actually sell
Value counts on `PRODUCT_NAME`, `BUNDLE_CODE_C`, `ADDONS_CODE_C` and `ELITA_BUNDLE_SKU_C` in `AFX_INSURANCE_POLICY`. **This is the product universe**, derived from what has been sold rather than from a catalogue, which is how the business asked for it to be built. A product that never appears carries a low prior rather than being excluded.

### T3B.2 ★ Add-on attach rates
What share of policies carry each add-on. Then the same split by state, by zip, and by base plan price band.

### T3B.3 ★ The quote to policy funnel
`AFX_QUOTE` is roughly 7K rows and `AFX_INSURANCE_POLICY` roughly 5.5K. Compare `ADDONSCODE_C` on the quote against `ADDONS_CODE_C` on the resulting policy.

**Which add-ons get dropped between being offered and being bought.** That is attach rate with a denominator, and it is the closest thing we have to a measured accept and decline rate.

### T3B.4 ★ The opt-out flags
`OPTOUTAC_C` and `OPTOUTAPPL_C` in `AFX_APPLICATION`. What share of customers were offered AC coverage or appliance coverage and declined it.

**These are recorded declined offers**, which is more than we thought existed anywhere. Report the fill rate and the decline rate, and whether decline varies by area, price band or housing age.

**Describe it, do not model on it.** This is affinity evidence, not propensity evidence. The propensity target stays cancellation. See the boundary section in `CLAUDE.md`.

### T3B.5 Product mix against persona and area
Product and add-on mix per zip, joined to the zip-level measures from T2.1 and T2.5. Do higher income areas buy more add-ons. Do older housing areas buy appliance coverage more often.

**This is the persona to product affinity matrix in its simplest form**, and it is exactly what the technical lead described: some segments have more affinity to product A and B, others to A and C.

### T3B.6 Does product mix relate to retention
Add-on count and bundle type against tenure and cancellation from Phase 1. Do customers who bought more coverage stay longer.

---

# Phase 4: service behaviour

**Blocked until the claims extract arrives.**

These questions were specified by the technical lead almost word for word: *"how long it has been served, how many times it has been revisited, how frequently this claim has been reopened, how many have been denied, how many approved, what scrutinized process it has, and each time for this product whether it has major defects or minor defects."*

### T4.1 Shape
Claims, distinct certificates, distinct master certificates, date range. Claims per certificate and per master certificate.

### T4.2 ★ How long we take
Distribution and tail, not just the mean, for `KPI_CUSTOMER_TURNAROUND_TIME_DAYS`, `KPI_TIME_TO_FIRST_VISIT_IN_DAYS`, `KPI_TIME_TO_SCHEDULE_SVC_DAY_DIFF` and `CLAIM_TAT`. Report median, p75, p90 and the worst cases. Averages hide exactly the experiences that make people leave.

### T4.3 ★ How many we approve and how many we deny
`CLAIM_NEW_CLAIM_STATUS` where D is Denied, C Closed, CN Cancelled, A Active, P Pending. Cross-check against `CLAIM_STATUS_GROUPED` and `OUTCOME_XCD`.

`KNOWN_NOT_PAID_CLAIM_FLAG` is four hardcoded claim numbers and is not a denial signal.

### T4.4 Repeat visits on the same appliance
Same `CERT_NUMBER` and `CLAIMED_DEVICE_TYPE` within 90 days. This says we told the customer it was fixed and it was not.

### T4.5 What outcome customers get
`OUTCOME_XCD`: repaired, replaced, benefit. And the mix by product and device type.

### T4.6 Major or minor defect by product
`CERT_CLAIM_ACTUAL_AMOUNT` and `CLAIM_COVERAGE_TYPE_CODE` grouped by `DEALER_PRODUCT_CODE` and `CLAIMED_DEVICE_TYPE`. **Which products break most, and which break expensively.** Directly feeds the affinity work.

### T4.7 What we pay out and what the customer pays
`CERT_CLAIM_ACTUAL_AMOUNT`, `NET_CLAIMS_PAID_AMOUNT`, `GROSS_CLAIMS_PAID_AMOUNT` on our side. `CLAIM_DEDUCTIBLE`, `SERVICE_FEE_COLLECTED_AMOUNT`, `DF_isDeductiblePaid` on theirs.

### T4.8 ★ Does service quality differ by vendor
`DF_VENDORID`. Five vendors appear: GPM, DispatchMe, Lessen, Corrigo, ServicePower. Turnaround, denial rate and repeat-visit rate for each.

**They will not perform equally, and this is immediately actionable by the business** regardless of what any model does later. Likely the highest-value single finding in the claims data.

### T4.9 Regional lifetime value
Per zip or state: average claims per household, average claim amount, and premium collected. **Deduplicate certificate attributes to one row per `CERT_NUMBER` before summing premium**, or the households that claimed most will have their premium counted several times.

Premium minus claims paid, per region, is the regional lifetime value figure.

### T4.10 Everything above, by geography
At the unit T0.3 established.

---

# Phase 5: the analysis that ties it together

**Blocked until Phase 1 and Phase 4 are both done.**

### T5.1 ★ Do areas with worse service show higher cancellation

| Step | What |
|---|---|
| A | Cancellation rate per area from the customer data, voluntary reasons only |
| B | Median turnaround and denial rate per area from the claims data |
| C | Merge on geography. Plot A against B |

Two aggregations and a merge. **No row-level join between claims and customers anywhere.**

If the relationship exists it is the headline of the whole document, and it is the evidence that a retention model would have something real to learn. If it does not exist, we found that out for the price of two queries rather than six weeks of modelling.

### T5.2 Does it hold across persona groups
Add the Phase 2 persona mix as a third dimension. Does the service-to-cancellation relationship hold everywhere, or only in some segments.

---

# Things to watch throughout

**The claims extract is 3,024 rows.** Every rate computed per zip will be thin, and many zips will have one or two claims. **Aggregate to state first, and only go to zip where the counts support it.** Never present a noisy zip-level map as if it were solid. Show the denominator next to every rate.

**Deduplicate before summing.** Certificate attributes repeat on every claim row.

**Report denominators everywhere.** A 40% cancellation rate on five policies is not a finding.

**Where a column turns out to be empty or unusable, say so in the writeup.** A documented gap is a finding. A silently dropped column is a hole someone else falls into later.

---

# What the deliverable looks like

One document, and the four-part story:

1. **Who our customers are.** How many, where, how long they stay, how they leave
2. **What service we give them.** How fast, how often we say no, where it goes wrong, which vendors differ
3. **Who lives in those areas.** Persona mix, how distinctive our book is, what the areas look like economically
4. **Whether the first two are related.** The service against cancellation picture

Plus a short list of what the data cannot answer and who needs to be asked.

Plain English. Every number traceable to a query. No model design in it, because the model design is supposed to follow from this rather than precede it.
