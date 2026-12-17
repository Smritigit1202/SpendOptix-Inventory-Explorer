# Data methodology and limitations

## 1. Source hierarchy
1. Publisher/owner disclosures and official app listings for product identity, supported devices, content and languages.
2. Independent audience research (e.g., Ormax, Ipsos, IAMAI/VTION, Sensor Tower) for market/category context.
3. Traffic intelligence providers for directional website traffic.
4. Assignment-provided values for the base CPM and monthly user columns.

A market/category report is not evidence of a specific publisher's audience distribution. A website visit count is not a unique monthly user count. An app download count is not MAU.

## 2. Known versus estimated
**Known from the assignment input:** property name, inventory type, CPM and monthly users as supplied. These are known only as input values, not verified facts about the market.

**Estimated:** platform, media format, category, language, floor CPM, metro reach, gender, age, household income and affinity. These should be displayed with an `Estimated` badge and `Low` confidence in the prototype.

## 3. Floor CPM
For demonstration only:
`estimated_floor_cpm = round_to_nearest_₹5(0.80 × supplied_CPM)`.
This is a modelling assumption, not a publisher quote or a market standard. Replace with actual deal/SSP floor rates when available.

## 4. Audience archetypes
The dataset uses broad category/device archetypes (general OTT, sports OTT, regional OTT, micro-drama OTT, CTV, news web, sports web, finance web, education web). These are informed directionally by public research on Indian OTT usage and app-category demographics. They are not direct publisher-level measurements.

The `methodology_id` in each record identifies the archetype used. Repeated distributions are intentional where the only defensible public basis is category-level. Do not claim precision beyond that.

## 5. Top 8 metro reach
The Top 8 metro share is a provisional archetype assumption. City shares are normalized illustrative allocations across Mumbai, Delhi, Bengaluru, Hyderabad, Chennai, Pune, Kolkata and Ahmedabad. They are not observed city-level publisher reach. The city counts sum to the Top 8 estimate for arithmetic consistency.

## 6. Filtered reach
- Within one multi-select dimension, selections combine with OR.
- Across dimensions, filters combine with AND.
- If no joint cross-tab exists, a transparent approximation for a property is:
  `estimated_filtered_reach = base_reach × gender_share × age_share × metro_share × other_independent_shares`.
- This assumes independence between audience dimensions, which is unlikely to be perfectly true. Label it `Modelled reach (estimated)` and show a methodology note. Do not present as observed reach.
- For multiple languages selected, use the share of audience matching at least one selected language only if that data exists. Do not add language shares because users can speak/watch multiple languages.

## 7. Multi-property overlap
The same person can use multiple publishers and devices. Without a deduplicated panel or identity graph, adding property audiences overstates unique people. Show property-level reach and gross delivery totals separately. Never label a sum of MAUs as unique reach.

## 8. Data caveats
- The assignment's monthly-user values are retained as input and not independently confirmed.
- Some names may refer to inventory packages or device portals rather than standalone publishers.
- OTT and CTV entries for the same brand remain separate inventory records because the environment and supplied CPM differ.
- The “Hindi News:Aaj Tak Live TV App” is kept as the assignment's named app inventory; `aajtak.in` remains a separate web property.
- “Premium video” is ambiguous. Keep video format and audience household-income segment separate. A premium inventory tier should be represented by its own field if confirmed.
- Affinities are inferred from content category, not measured interest segments.
