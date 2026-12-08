# FloodWatch Nairobi

A responsive, frontend-only flood early-warning demonstration for the 2027 WFEO Hackathon — Challenge 4: Resilient Urban and Territorial Transport Systems (SDG 11).

## Run locally

Open `index.html` in a modern browser. No build step, package installation or API key is required. The interface is responsive and includes a scenario simulator.

## Nairobi case study data

The dashboard combines official county context with synthetic operational data:

- **Population:** 4,397,073 and **households:** 1,506,888, from the 2019 Kenya Population and Housing Census (KNBS).
- **Sub-county population:** published 2019 KNBS totals for Dagoretti, Embakasi, Kamukunji, Kasarani, Kibra, Lang'ata, Makadara, Mathare, Njiru, Starehe and Westlands.
- **County context:** Nairobi City County CIDP 2023–2027, including county area, river systems (Nairobi, Ngong and Kabuthi), rainfall seasons, runoff context and drainage / transport priorities.
- **Illustrative monitoring areas:** Kibra, Mathare, Nairobi Central, Viwandani, Dandora and Ruai. These are scenario labels, not verified sensor installation sites or a certified flood-hotspot inventory.

Sources:
- Nairobi City County, *County Integrated Development Plan 2023–2027*: https://nairobiassembly.go.ke/ncca/wp-content/uploads/2023/04/NAIROBI-CITY-COUNTY-INTEGRATED-DEVELOPMENT-PLAN-FOR-2023-2027.pdf
- Kenya National Bureau of Statistics, *2019 Kenya Population and Housing Census*: https://www.knbs.or.ke/reports/kenya-census-2019/
- KNBS, *Volume I: Population by County and Sub-County*: https://www.knbs.or.ke/wp-content/uploads/2023/09/2019-Kenya-population-and-Housing-Census-Volume-1-Population-By-County-And-Sub-County.pdf

The population baseline is the **2019 census**, not a current population estimate. County context is factual; sensor levels, alert events, household test records, node placement and the schematic routing sequence are simulated for demonstration. The schematic is not a surveyed map or validated river-flow model.

## Prototype features

- Nairobi county profile with census population by sub-county.
- Schematic Nairobi monitoring corridor and area labels.
- Six simulated water-level sensor nodes with editable Watch, Warning and Danger thresholds.
- State evaluation: Normal, Watch, Warning and Danger.
- Alert logging on upward state transitions and all-clear events.
- Illustrative downstream targeting: Watch targets the local area; Warning includes the next scenario area; Danger includes all subsequent scenario areas. This ordering is a software demonstration, not a verified hydrological network.
- Synthetic household registry with English/Kiswahili labels and priority-support flags.
- Heavy-rain scenario simulator and responsive operations dashboard.

## Important limitations

This repository contains a **frontend-only simulation**. It does not connect to ESP32 hardware, live sensors, a backend database, a verified GIS flood map, or an SMS/WhatsApp gateway. No messages are transmitted. Household records are fictional and do not come from a county register. The prototype does not provide real-time flood status or emergency instructions. Shelter names and evacuation routes are intentionally not invented or configured.

Do not use this demo for real emergency decisions. Before operational deployment, the project needs locally validated hydrology and GIS data, surveyed sensor sites, calibrated thresholds, verified evacuation destinations/routes, consent-based household data collection, privacy controls, false-alarm safeguards, backend monitoring and tested message delivery.

## Proposed engineering architecture

ESP32 + waterproof water-level sensor + solar/battery power → GSM or LoRa uplink → ingestion API → readings store and escalation rules → SMS gateway → consented household contacts and operations dashboard.

This is a proposed architecture, not functionality already implemented in this repository.
