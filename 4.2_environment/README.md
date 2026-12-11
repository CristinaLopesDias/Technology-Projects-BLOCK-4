
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
*Give one‑sentence findings for (a) the data‑centre operator or (b) the digital platform. State the single most impactful improvement you recommend to each, with one reason why it would help.*

---

## 2) Case A — Data‑centre operator: <Operator name>

### 2.1 What they report (energy, carbon by scope, water)
*Bullet the most recent **quantitative** facts the operator discloses. Include any notes on Scope 1/2/3, renewable/clean‑power strategy, and **water** (e.g., WUE or water‑reduction initiatives). Each item should end with an inline citation link.*

- Example: "Scope 2 (location‑based) trend in region X …" (source)
- Example: "Water reporting / WUE (if published) …" (source)

### 2.2 LB vs MB in practice (2–4 sentences)
*Explain the difference between **location‑based (LB)** and **market‑based (MB)** emissions for electricity, and why LB is the right view for **engineering choices** (region/time). If available, add one sentence referencing your operator’s cloud carbon tooling (e.g., AWS CCFT, Google Carbon Footprint, Azure Carbon Optimisation) and what it shows.*

### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
*Discuss siting/latency vs. carbon trade‑offs and **water** considerations (evaporative vs air/refrigerant cooling; potential **peak‑day water spikes**). Cite at least **two** sources here.*

---

## 3) Case B — Digital platform: <Platform name>

### 3.1 What’s public (policies, metrics)
*Summarise what the platform or its parent company reports about energy/carbon (by scope where applicable) and any relevant targets or initiatives. Use concrete numbers where possible and cite.*

### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
*Identify the dominant workloads (e.g., video streaming vs. AI inference) and describe **one** realistic way to reduce LB emissions **without harming user experience** (e.g., time‑shifting non‑urgent batch work, region choice for background analytics, demand‑shaping during dirty hours). Cite at least one supporting source.*

### 3.3 Water awareness (3–5 sentences)
*If the platform operates first‑party data centres (or relies heavily on hyperscalers in water‑stressed regions), note potential WUE/peak‑day implications. If no data is available, state that and explain what should be reported.*


---

## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**: *Write 2–4 sentences. Make it specific, feasible this year (e.g., expand region‑level LB transparency; heat‑reuse; publish WUE and peak‑day capacity; carbon‑aware job slots).*

-GOOGLE SHOULD USE MORE MARKET-BASED FIGURES. THIS WOULD ALLOW CUSTOMERS AND ENGINEERS IDENTIFY THE CLEANEST REGIONS AND OPERATINGS PERIODS IN WATER-STRESSED AREAS. MAKE THE ALGORITHMS LIGHTER, FASTER, AND SIMPLER, TO WASTE LESS ELETRICITY., SCHEDULING THEIR TRAINING IN THE CALMER HOURS, IF THEY ARE IN THE SUMMER SHOULD RUN THE PROGRAMS IN THE LATER HOURS AFTER THE RUSH TIME, IF THEY ARE IN THE WINTER RUN THE PROGRAMS DURING THE DAY.
- 
- **For the platform**: *Write 2–4 sentences. Example themes: default carbon‑aware scheduling for non‑urgent tasks; nudge background jobs to low‑carbon regions; lightweight formats/bitrates at no QoE loss; publish more granular impact data.*

-YOU TUBE  NEED TO BE AWARE ABOUT THE WATER WASTE, SCHEDULKING FOR NON-URGENT BACKGROUND COMPUTING, VIDEO ENCODING, ANALYTICS AND RECOMEMENDATION-MODEL TRAINING. THEY CAN RUN THE PROGRAMS WHEN THE TEMPERATURE IS LOWER AND THE ELETRICITY IS CLEANER, YOU TUBE SHOULD ALSO PUBLISH PLATFORM-SPECIFIC ELETRICITY, CARBON AND WATER ESTIMATES.

---

## References (numbered list with links)
*List every source you cited, as a numbered list. Use direct links to official reports or reputable analyses. Example:*  
1. *Organisation/Report title (Year).* [Link](https://example.org)  
2. *Provider tool or dashboard doc.* [Link](https://example.org)
1. Google (2026). Environmental Report – FY2025. Official report covering energy consumption, Scope 1, 2 and 3 emissions, carbon-free energy, data-centre efficiency and water consumption.
Read the 2026 Environmental Report (PDF)

2. Google Sustainability (2026). 2026 Environmental Report – Key Findings.
Google Sustainability

3. Google Cloud. Carbon Footprint. Documentation explaining location-based and market-based emissions reporting and regional cloud emissions.
Google Cloud Carbon Footprint

4. International Energy Agency (2025). Energy and AI – Executive Summary. Analysis of data-centre electricity consumption and the geographical concentration of electricity demand.
IEA – Energy and AI

5. BEREC (2026). External Study on Data Centres. Analysis of data-centre cooling technologies, WUE and water-stress considerations.
BEREC – Data Centres Study (PDF)

6. Ofcom (2022). Carbon Emissions of Streaming and Digital Terrestrial Television. Analysis of the environmental impacts of video streaming, network infrastructure and viewing devices.
Ofcom – Streaming Carbon Emissions (PDF)

7. Google Research / IEEE (2023). Carbon-Aware Computing for Datacenters. Research explaining how flexible computing workloads can be shifted to periods with cleaner electricity.
IEEE – Carbon-Aware Computing for Datacenters
> **Tips**: Prefer recent operator/platform sustainability reports; electricity‑sector analyses (e.g., IEA/EIA); major cloud carbon‑tool docs (AWS CCFT / Google Carbon Footprint / Azure Carbon Optimisation). Match each number to an inline citation in the text like this: `[1]`.

---

## Optional appendix (delete if unused)
- **Figure A1**: *Intensity vs time for two regions with your recommended window highlighted.*
- **Data extraction notes**: *Where you pulled numbers from (page/table), any assumptions.*
- **Glossary (one‑liners)**: *LB, MB, WUE, Scope 1/2/3.*
Term	Meaning
LB	Location-based emissions calculated using the local electricity grid mix.
MB	Market-based emissions accounting for contractual electricity purchases.
WUE	Water Usage Effectiveness: water consumed per unit of IT energy.
Scope 1	Direct emissions from sources owned or controlled by a company.
Scope 2	Indirect emissions from purchased electricity, heating and cooling.
Scope 3	Other indirect emissions across the company's value chain.
PUE	Power Usage Effectiveness: total facility energy divided by IT equipment energy.
CFE	Carbon-free energy, including qualifying renewable and other carbon-free sources.
---

### Formatting hints (delete after drafting)
- Use short paragraphs, bullets, and tables sparingly for clarity.
- Keep units consistent (e.g., gCO₂/kWh; kgCO₂). If you compute anything, show the formula.
- Prefer **location‑based** data for comparisons across regions/times; mention MB only to explain the accounting difference.
- Avoid vague claims (e.g., “green”, “sustainable”) unless backed by a specific metric and citation.
