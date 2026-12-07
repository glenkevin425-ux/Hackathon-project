# FloodWatch

A responsive, light-mode flood early-warning prototype for the 2027 WFEO Hackathon — Challenge 4: Resilient Urban and Territorial Transport Systems (SDG 11).

## Run locally

Open `index.html` in a modern browser. There is no build step or package installation.

## Prototype features

- Five connected zones ordered upstream to downstream: Hillview, Estate, Market, Riverside and Bridge Road.
- Five simulated sensor nodes with editable Watch, Warning and Danger thresholds.
- State evaluation: Normal, Watch, Warning and Danger.
- Alert logging on upward state transitions and all-clear events.
- Downstream alert targeting: Watch targets the sensor's zone; Warning includes the next downstream zone; Danger includes all downstream zones.
- Synthetic household registry with English/Kiswahili language labels and priority-support flags.
- Storm scenario simulator and responsive operations dashboard.

## Important limitations

This repository currently contains a **frontend-only simulation**. It does not connect to ESP32 hardware, a live sensor network, a backend database, a live map, or an SMS/WhatsApp gateway. Sensor readings and household records are synthetic. Alert delivery is simulated only. Shelter names and evacuation routes are not configured.

Do not use this demo for real emergency decisions. Before operational deployment, the system needs locally calibrated sensors and thresholds, verified evacuation destinations/routes, consent-based household data collection, privacy controls, false-alarm safeguards, backend monitoring and tested message delivery.

## Proposed next engineering steps

1. Define the sensor-to-server ingestion contract and device authentication.
2. Implement persistent storage for zones, sensors, readings, households, alerts and delivery receipts.
3. Implement a rules service with sustained-reading / sensor-agreement safeguards for critical alerts.
4. Integrate an SMS gateway and bilingual, accessible message templates.
5. Add offline buffering, sensor-health monitoring, audit logs and deployment documentation.
6. Validate the design with local hydrology, transport authorities and community stakeholders.

## Architecture direction

ESP32 + waterproof water-level sensor + solar/battery power → GSM or LoRa uplink → ingestion API → readings store and escalation rules → SMS gateway → consented household contacts and operations dashboard.

This is a proposed architecture, not functionality already implemented in this repository.
