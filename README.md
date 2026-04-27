# Operational Scheduling for DHN

**Technical Manual & Service Specification v1.0**

**Author:** VEO
**Last updated:** Feb 2026

---

## 1. Business Context & Definitions

This service focuses on generating **optimal operational schedules** for district heating networks (DHN) using AI-driven and optimisation-based approaches.

It converts:

* Demand forecasts
* Real-time operational data

into **actionable control strategies** that guide how the system should operate over short-term horizons.

---

### Objectives

* Align heat production with demand
* Reduce energy losses
* Avoid peak inefficiencies
* Improve operational efficiency
* Support proactive decision-making

---

### Key Concepts

* **Operational Scheduling**
  Planning how the network operates over time (temperatures, flows, loads).

* **Demand Forecast Integration**
  Use of predicted heating demand as the primary input for scheduling decisions.

* **Control Variables**
  Adjustable system parameters:

  * Supply temperature
  * Flow distribution
  * Load allocation

* **Efficiency Optimisation**
  Minimising energy waste and operational costs.

* **Short-Term Horizon**
  Typically intra-day or daily planning windows.

---

## 1.1 Veolia Context

This service is developed within the **Torrelago district heating network**, and operates as a higher-level decision layer on top of:

* **Service 1 – Heating Consumption Optimisation**
* **Service 2 – Heating Demand Forecasting**
* **Service 3 – Digital Twin**
* **Service 4 – Anomaly Detection**

---

### Role in the DHN Ecosystem

| Service       | Role                                    |
| ------------- | --------------------------------------- |
| Service 1     | Defines consumption baseline            |
| Service 2     | Provides demand forecasts               |
| Service 3     | Enables simulation of scenarios         |
| Service 4     | Detects abnormal conditions             |
| **Service 5** | Generates optimal operational schedules |

---

### Operational Value

The service allows operators to:

* Plan production proactively
* Adjust system behaviour before demand peaks
* Reduce inefficiencies and operational risks
* Improve coordination between production and distribution

---

## 2. Problem Statement

The goal is to develop a **forecast-driven operational scheduling service** that:

* Uses predicted demand and real-time system data
* Generates optimal operational plans
* Respects system constraints
* Improves efficiency and reliability

---

### Inputs

* Demand forecasts (Service 2)
* Historical consumption data (Service 1)
* Digital twin insights (Service 3)
* Anomaly signals (Service 4)
* Operational variables:

  * Supply/return temperatures
  * Flow rates
  * Thermal power
  * Control variables (valves, pumps)
* Weather data

---

### Outputs

* Optimal operational schedules
* Supply temperature setpoints
* Load distribution strategies
* Time-based control trajectories

---

## 3. Data Description

The service uses the same dataset structure as Services 1–4.

---

## 3.1 Operational & Energy Variables

| Variable               | Variable name                | Type  | Unit | Description       |
| ---------------------- | ---------------------------- | ----- | ---- | ----------------- |
| Central water meter    | central_water_meter          | Float | m³   | Water consumption |
| Boiler energy counters | boiler1/2/3_energy_counter   | Float | kWh  | Boiler production |
| Gas energy             | gas_boilers_energy_15min     | Float | kWh  | Gas production    |
| Gas consumption        | corrected_gas_counter        | Float | Nm³  | Gas usage         |
| Electricity            | central_electric_meter_15min | Float | kWh  | Plant electricity |
| Phase energy           | phase1/2_energy_counter      | Float | kWh  | Consumption       |

---

## 3.2 Substation Variables

| Variable          | Variable name             | Unit |
| ----------------- | ------------------------- | ---- |
| Heating energy    | heating_energy_substation | kWh  |
| DHW energy        | dhw_energy_substation     | kWh  |
| Secondary circuit | heating_energy_2nd        | MWh  |

---

## 3.3 Hydraulic & Power Variables

| Variable      | Variable name     | Unit |
| ------------- | ----------------- | ---- |
| Heating flow  | heating_flow_rate | m³/h |
| DHW flow      | dhw_flow_rate     | m³/h |
| Heating power | heating_power     | kW   |
| DHW power     | dhw_power         | kW   |

---

## 3.4 Temperature Variables

| Variable    | Variable name         | Unit |
| ----------- | --------------------- | ---- |
| Supply temp | heating_supply_temp   | °C   |
| Return temp | heating_return_temp   | °C   |
| DHW supply  | dhw_supply_temp       | °C   |
| DHW return  | dhw_return_temp       | °C   |
| Setpoint    | heating_temp_setpoint | °C   |

---

## 3.5 Control Variables

| Variable       | Variable name  | Unit |
| -------------- | -------------- | ---- |
| Valve position | valve_position | %    |
| Pump speed     | pump_speed     | %    |

---

## 4. Analytics, Scope & Update Frequency

### Temporal Scope

* Short-term operational horizons:

  * Intra-day
  * Daily scheduling
* Rolling historical context (multi-year data)

---

### Update Frequency

* On-demand scheduling
* Potential near real-time updates (future integration)

---

### Methodology and Technical Approach

The service follows a **forecast-driven optimisation framework**:

---

#### 1. Demand Forecast Input

* Uses outputs from **Service 2**
* Defines expected load profile

---

#### 2. Constraint Definition

Operational constraints include:

* Temperature limits
* Network capacity
* Equipment limits
* Efficiency targets

---

#### 3. Optimisation Layer

Uses:

* Mathematical optimisation
* Rule-based strategies
* Data-driven adjustments

---

#### 4. Digital Twin Integration

* Simulates schedules before application
* Evaluates impact using **Service 3**

---

#### 5. Anomaly Awareness

* Avoids scheduling under abnormal conditions
* Uses signals from **Service 4**

---

#### 6. Output Generation

Produces:

* Optimal control trajectories
* Time-based schedules
* Operational recommendations

---

## 5. Service Outputs

### Core Outputs

* Supply temperature schedules
* Load distribution plans
* Operational timelines

---

### Format

* Time-series control trajectories
* Visual schedules (graphs, dashboards)

---

### Additional Outputs

* Efficiency indicators
* Peak load reduction plans
* Scenario-based schedules

---

## 6. Evaluation Protocols & Metrics

### Evaluation Objectives

* Efficiency improvement
* Peak reduction
* Operational feasibility

---

### Validation Approach

* Historical simulation (backtesting)
* Comparison with baseline strategies
* Scenario evaluation

---

### Key Metrics

* Energy savings (%)
* Peak load reduction
* Forecast vs actual alignment
* Operational feasibility

---

## 7. Implementation & Availability

* Developed in **Jupyter Lab environment**
* Uses:

  * Historical data
  * Real-time inputs

---

### Current Status

* Offline analysis
* Scenario evaluation

---

### Future Deployment

* Integration into **EnerTEF platform**
* Real-time scheduling capability
* API-based deployment

---

### Architecture

* Modular design:

  * Data ingestion
  * Forecast integration
  * Optimisation engine
  * Output generation

---

## 8. Integration with Other Services

| Service   | Contribution           |
| --------- | ---------------------- |
| Service 1 | Baseline behaviour     |
| Service 2 | Demand forecast        |
| Service 3 | Simulation validation  |
| Service 4 | Anomaly filtering      |
| Service 5 | Operational scheduling |

---

## 9. Final Notes

This service represents the **decision-making layer of the DHN ecosystem**, enabling:

* Predictive and proactive operation
* Reduced inefficiencies and losses
* Better coordination between production and demand
* Improved resilience and system performance

It transforms data and forecasts into **real operational actions**, bridging analytics and control.
