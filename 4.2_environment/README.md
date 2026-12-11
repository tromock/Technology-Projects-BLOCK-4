
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
*Give one‑sentence findings for (a) the data‑centre operator or (b) the digital platform. State the single most impactful improvement you recommend to each, with one reason why it would help.*
Google has made progress in improving energy efficiency and purchasing clean energy. In its 2026  Environments report, Google  reported  that its data  centres achieved an average Power Usage Effectiveness (PUE) of 1.09 in 2025. However , its total enviromental impact continues to grow because of increse demand for AI and digital services.
---
The most important improvement for the Google would be  to increase the use of carbon-free electricity in every region and hour .
## 2) Case A — Data‑centre operator: Google

### 2.1 What they report (energy, carbon by scope, water)
*Bullet the most recent **quantitative** facts the operator discloses. Include any notes on Scope 1/2/3, renewable/clean‑power strategy, and **water** (e.g., WUE or water‑reduction initiatives). Each item should end with an inline citation link.*
   - Google publishes environmental information through its annual Environmental Report. The latest report covers the company's performance during 2025.
- Energy and carbon emissions :
  Scope1: Google reported approximatly 86,100  tonnes of CO₂e in 2025. These emissions mainly came from natural gas, backup generators, company vehicles and refrigerant leaks .
  Scope 2: Approximately 2.815 million tonnes of CO₂e were reported in 2025. This was a 3% decrease compared with 2024 , despite a 37% increase in electricity consumption
  Scope 3 : Google reported approximately 11.6 million tonnes of ambition-based Scope 3 emission . These reflects the emissions associated with electricity grids where its facilities operate 
- Example: "Water reporting / WUE (if published) …" (source)

### 2.2 LB vs MB in practice (2–4 sentences)
*Explain the difference between **location‑based (LB)** and **market‑based (MB)** emissions for electricity, and why LB is the right view for **engineering choices** (region/time). If available, add one sentence referencing your operator’s cloud carbon tooling (e.g., AWS CCFT, Google Carbon Footprint, Azure Carbon Optimisation) and what it shows.*
- Location-based emission measure the carbo intensity of the electricity grid in teh region where a data centre operates, Market-based emissions consider renewable energy , certificates and other electricity purchasing agreements
- For engineering decisions , location -based emissions are particularly important because they show the environmental impact of using electricity in a specific region. Engineers can use this information to select data-centre locations, improve energy efficiency and schedule workloads when local electricity is cleaner .
- <img width="1022" height="679" alt="image" src="https://github.com/user-attachments/assets/00617574-7eb6-47db-9beb-9324e508fefa" />


- 
### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
*Discuss siting/latency vs. carbon trade‑offs and **water** considerations (evaporative vs air/refrigerant cooling; potential **peak‑day water spikes**). Cite at least **two** sources here.*
Google must balance data-center location, network performance, electricity availabilyty and environment ipmact. Bulding facilities close to user can reduce network latency, but these locations may have electricity gridg with higher carbon intensity or limited power capacity. The Internation in certain regions, creating additional pressure on local elecricity systems.

Water is another important issue. Evaporative cooling can reduce electricity consumption but requires water, which may create problems in areas experiencing water shortages. Air-based cooling can reduce direct water consumption, althoungt it may increase electricity requirements depending in the climate and system disigh. High temperatures during simmer can also increase cooling demand and create peak-day water consumption. Google should therefore publish information about daily water demand, local water availability and coling nethods. This would help comminities understand the impact of new facilities.
---

## 3) Case B — Digital platform: Youtube 

### 3.1 What’s public (policies, metrics)
*Summarise what the platform or its parent company reports about energy/carbon (by scope where applicable) and any relevant targets or initiatives. Use concrete numbers where possible and cite.*
 - YouTube is part of Alphabet, and its environmental impact is connected to Google's wider digital infrastructure.

Alphabet publishes environmental information, but its reports do not provide a complete, separate breakdown of YouTube's electricity consumption and carbon emissions.

The following information is available at the parent-company level:

Alphabet reported approximately 14.5 million tonnes of ambition-based CO₂e emissions in 2025 
Scope 2 market-based emissions were approximately 2.815 million tonnes of CO₂e 
Scope 3 ambition-based emissions reached approximately 11.6 million tonnes of CO₂e, representing around 80% of its total ambition-based footprint 
Google signed agreements to purchase more than 12 GW of additional clean energy in 2025 
Google is investing in more energy-efficient computing infrastructure and AI hardware to reduce electricity consumption 
These figures represent Alphabet and Google operations, not YouTube alone. Therefore, it is not possible to calculate YouTube's exact environmental footprint from the published figures.


### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
*Identify the dominant workloads (e.g., video streaming vs. AI inference) and describe **one** realistic way to reduce LB emissions **without harming user experience** (e.g., time‑shifting non‑urgent batch work, region choice for background analytics, demand‑shaping during dirty hours). Cite at least one supporting source.*
YouTube's main activities include video streaming, video encoding, content storage, recommendations, advertising and AI-powered features. These activities require computing power and electricity across data centres and communication networks.

One realistic improvement would be to introduce carbon-aware scheduling for non-urgent computing tasks. For example, video processing, background analytics and some recommendation-model training could be moved to times when electricity grids have lower carbon intensity. This would reduce location-based emissions without affecting normal video playback.

Real-time streaming should remain available because users expect videos to load quickly and play without interruptions. The IEA identifies workload shifting and flexible data-centre operations as potential ways to reduce pressure on electricity systems 

Research on video streaming also shows that electricity consumption occurs across the entire delivery chain, including data centres, networks, routers and viewing devices. Therefore, improving data-centre efficiency alone cannot remove the environmental impact of video streaming 

### 3.3 Water awareness (3–5 sentences)
*If the platform operates first‑party data centres (or relies heavily on hyperscalers in water‑stressed regions), note potential WUE/peak‑day implications. If no data is available, state that and explain what should be reported.*

YouTube relies on Google's data-centre infrastructure, so its services indirectly contribute to the water consumption associated with cooling and electricity generation.

Google reported that its data centres consumed approximately 10.523 billion US gallons of water in 2025 [1]. However, the company does not provide a separate water footprint for YouTube.

This makes it difficult to understand how much water is required to deliver an hour of YouTube video content. YouTube should publish estimated water consumption per hour of streaming and explain the differences between regions.

It would also be useful to report peak-day water consumption and the percentage of water supplied from freshwater, recycled water and other sources.
---
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/4018fd42-49aa-4bdb-a8a0-aa1d05e1db30" />

## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**: *Write 2–4 sentences. Make it specific, feasible this year (e.g., expand region‑level LB transparency; heat‑reuse; publish WUE and peak‑day capacity; carbon‑aware job slots).*  
- **For the platform**: *Write 2–4 sentences. Example themes: default carbon‑aware scheduling for non‑urgent tasks; nudge background jobs to low‑carbon regions; lightweight formats/bitrates at no QoE loss; publish more granular impact data.*

For Google Data Centres:
Google should publish more detailed regional information about location-based emissions and water consumption. This should include hourly electricity carbon intensity, WUE and peak-day water demand. Such information would help engineers choose better locations, improve cooling systems and move workloads to cleaner electricity periods. It would also make environmental reporting more transparent.

For YouTube:
YouTube should introduce carbon-aware scheduling for non-urgent activities, such as video encoding, background analytics and AI model training. These tasks could run in regions and periods with lower electricity carbon intensity. YouTube should also publish a separate environmental report showing its estimated electricity consumption, carbon emissions and water footprint. These improvements could reduce environmental impacts without negatively affecting the normal streaming experience.

References
---
Google (2026). 2026 Environmental Report.
  https://sustainability.google/google-2026-environmental-report/

Google Cloud (2026). Carbon Footprint Reporting Methodology.
  https://docs.cloud.google.com/carbon-footprint/docs/methodology

International Energy Agency (2025). Energy and AI.
  https://www.iea.org/reports/energy-and-ai

ETSI (2026). Study on Media Energy Consumption Exposure and Evaluation Framework (TR 126 942).
  https://www.etsi.org/deliver/etsi_tr/126900_126999/126942/19.00.00_60/tr_126942v190000p.pdf

International Energy Agency (2026). Key Questions on Energy and AI.
  https://www.iea.org/reports/energy-and-ai
  
## References (numbered list with links)
*List every source you cited, as a numbered list. Use direct links to official reports or reputable analyses. Example:*  
1. *Organisation/Report title (Year).* [Link](https://example.org)  
2. *Provider tool or dashboard doc.* [Link](https://example.org)

> **Tips**: Prefer recent operator/platform sustainability reports; electricity‑sector analyses (e.g., IEA/EIA); major cloud carbon‑tool docs (AWS CCFT / Google Carbon Footprint / Azure Carbon Optimisation). Match each number to an inline citation in the text like this: `[1]`.

---

## Optional appendix (delete if unused)
- **Figure A1**: *Intensity vs time for two regions with your recommended window highlighted.*
- **Data extraction notes**: *Where you pulled numbers from (page/table), any assumptions.*
- **Glossary (one‑liners)**: *LB, MB, WUE, Scope 1/2/3.*

---

### Formatting hints (delete after drafting)
- Use short paragraphs, bullets, and tables sparingly for clarity.
- Keep units consistent (e.g., gCO₂/kWh; kgCO₂). If you compute anything, show the formula.
- Prefer **location‑based** data for comparisons across regions/times; mention MB only to explain the accounting difference.
- Avoid vague claims (e.g., “green”, “sustainable”) unless backed by a specific metric and citation.
