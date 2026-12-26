# PhantomPowerAI

**Smart Hidden Electricity Waste Detector**

> Stop Wasting Electricity You Can't See!

PhantomPower AI is a proposed IoT-based electricity monitoring system
designed to identify hidden electricity consumption caused by appliances
left in standby mode. It measures appliance-level electrical usage,
classifies appliance states, estimates standby energy and cost, and can
switch off selected non-essential loads only after user approval.

This repository README is an initial project document based on the
project development report dated 22 December 2026. The system is a
proposed prototype; implementation and test results are not yet claimed.

## 1. Problem Statement

Many household appliances continue to consume electricity even when they
appear to be switched off. This is commonly known as **phantom power**
or **standby power**.

Examples include televisions, set-top boxes, chargers, microwaves and
computers. Households often cannot identify which appliance is
responsible for this hidden consumption or estimate its contribution to
the electricity bill.

For illustration, a continuous 10 W standby load consumes approximately
7.2 kWh in 30 days. At an assumed tariff of ₹8 per unit, this would cost
approximately ₹58 per month. Actual consumption and tariffs vary.

## 2. Project Objectives

-   Measure voltage, current, active power, power factor and energy for
    each monitored appliance.
-   Classify each appliance as **active**, **standby** or **off**.
-   Estimate standby energy consumption and its cost on daily and
    monthly bases.
-   Allow user-approved switching of selected non-essential appliances.
-   Provide manual override for switching controls.
-   Answer user questions using measured data and generate monthly
    savings reports.

## 3. Proposed Features

  -----------------------------------------------------------------------
  Feature                             Description
  ----------------------------------- -----------------------------------
  Appliance monitoring                Collect electrical readings for
                                      each monitored channel.

  State classification                Identify whether an appliance is
                                      active, in standby or off.

  Standby waste detection             Flag low but non-zero consumption
                                      during idle periods.

  Cost estimation                     Calculate standby energy cost using
                                      the configured tariff.

  Controlled switching                Switch off approved appliances
                                      through a relay, subject to user
                                      rules.

  Manual override                     Allow the user to retain control of
                                      appliance switching.

  Dashboard                           Display appliance usage, standby
                                      waste and estimated savings.

  AI assistant                        Explain measured consumption and
                                      answer questions in simple
                                      language.

  Reports                             Present daily and monthly energy
                                      and savings summaries.
  -----------------------------------------------------------------------

## 4. System Architecture

The proposed system contains the following layers:

  -----------------------------------------------------------------------
  Layer                   Components              Responsibility
  ----------------------- ----------------------- -----------------------
  Sensing and control     Metering modules,       Measure appliance loads
                          relays, ESP32           and perform approved
                                                  switching.

  Local interface         OLED display, buzzer,   Show local status,
                          push button             alerts and manual
                                                  override.

  Communication           Wi-Fi, MQTT broker      Transfer readings and
                                                  control commands.

  Backend                 Python, Flask, MySQL    Store readings and run
                                                  analysis.

  Application             React.js dashboard      Display charts,
                                                  settings and chat
                                                  interface.

  Intelligence            Machine-learning model, Classify appliance
                          Generative AI API       states and explain
                                                  results.
  -----------------------------------------------------------------------

## 5. Data Flow Diagram (DFD)

The diagrams below describe the **proposed** information flow. They are
logical diagrams, not evidence that the system has already been
implemented.

### DFD Level 0 --- Context Diagram

``` mermaid
flowchart LR
    U[User] -->|Settings, questions, approval| P((PhantomPower AI System))
    P -->|Usage, alerts, cost and savings reports| U

    A[Household Appliances] -->|Electrical load| S[Metering Modules and ESP32]
    S -->|Readings through Wi-Fi and MQTT| P
    P -->|Approved switching command| S
    S -->|Relay control| A

    P <-->|Prompt and measured-data explanation| AI[Generative AI Service]
```

### DFD Level 1 --- Main Processes

``` mermaid
flowchart TB
    AP[Monitored Appliances] --> P1((1. Measure Electrical Usage))
    P1 -->|Voltage, current, power, energy| P2((2. Send Readings))
    P2 -->|Wi-Fi / MQTT| P3((3. Store Readings))
    P3 <--> D1[(D1: MySQL Database)]

    D1 --> P4((4. Classify Appliance State))
    P4 -->|Active / Standby / Off| P5((5. Detect Standby Waste))
    P5 --> P6((6. Calculate Energy and Cost))
    P6 --> D2[(D2: Usage and Savings Records)]

    U[User] -->|Dashboard request and settings| P7((7. Dashboard and User Controls))
    D1 --> P7
    D2 --> P7
    P7 -->|Charts, alerts and reports| U

    U -->|Question| P8((8. AI Assistant))
    D1 -->|Measured values| P8
    P8 <-->|Explanation request and response| AI[Generative AI API]
    P8 -->|Plain-language answer| U

    U -->|Approval or manual override| P9((9. Validate Switching Rule))
    P9 -->|Approved command only| R[ESP32 and Relay]
    R -->|Switch selected load| AP
```

### DFD Process Notes

1.  Metering modules collect electrical readings for each monitored
    channel.
2.  The ESP32 sends readings to the backend over Wi-Fi using MQTT.
3.  The backend stores timestamped readings and related channel
    information.
4.  A baseline threshold and a Random Forest model are proposed for
    appliance-state classification.
5.  Low but non-zero consumption during an idle period is flagged as
    possible standby waste.
6.  The backend calculates energy, estimated cost and savings figures.
7.  The dashboard presents the results to the user.
8.  The AI assistant receives measured figures from the backend and
    explains them. It should not invent consumption values.
9.  Relay commands must follow user-approved rules. Free-form AI output
    must never directly control relays.

## 6. Entity Relationship Diagram (ERD)

The following is an initial logical database design inferred from the
project requirements. It is a proposed schema and may be refined during
implementation.

``` mermaid
erDiagram
    USER ||--o{ APPLIANCE : owns
    APPLIANCE ||--o{ CHANNEL : assigned_to
    CHANNEL ||--o{ METER_READING : records
    CHANNEL ||--o{ APPLIANCE_STATE : has
    CHANNEL ||--o{ RELAY_EVENT : controlled_by
    USER ||--o{ CONTROL_RULE : configures
    APPLIANCE ||--o{ CONTROL_RULE : governed_by
    USER ||--o{ AI_CONVERSATION : starts
    AI_CONVERSATION ||--o{ AI_MESSAGE : contains
    USER ||--o{ SAVINGS_REPORT : receives

    USER {
        int user_id PK
        string name
        string email
        string password_hash
        datetime created_at
    }

    APPLIANCE {
        int appliance_id PK
        int user_id FK
        string appliance_name
        string appliance_type
        string location
        boolean auto_control_enabled
    }

    CHANNEL {
        int channel_id PK
        int appliance_id FK
        string channel_name
        string hardware_address
        boolean is_enabled
    }

    METER_READING {
        bigint reading_id PK
        int channel_id FK
        datetime recorded_at
        float voltage
        float current
        float active_power
        float power_factor
        float energy_kwh
        string relay_state
    }

    APPLIANCE_STATE {
        bigint state_id PK
        int channel_id FK
        datetime classified_at
        string state_label
        float confidence
        string classification_method
    }

    RELAY_EVENT {
        bigint event_id PK
        int channel_id FK
        datetime event_time
        string requested_action
        string approval_status
        string execution_status
        string event_source
    }

    CONTROL_RULE {
        int rule_id PK
        int user_id FK
        int appliance_id FK
        string rule_name
        boolean user_approval_required
        boolean is_enabled
    }

    AI_CONVERSATION {
        bigint conversation_id PK
        int user_id FK
        datetime started_at
    }

    AI_MESSAGE {
        bigint message_id PK
        bigint conversation_id FK
        string sender
        text message_text
        datetime sent_at
    }

    SAVINGS_REPORT {
        bigint report_id PK
        int user_id FK
        date period_start
        date period_end
        float standby_energy_kwh
        float estimated_cost
        float estimated_savings
        datetime generated_at
    }
```

## 7. Proposed Technology Stack

  -----------------------------------------------------------------------
  Area                                Proposed technology
  ----------------------------------- -----------------------------------
  Microcontroller                     ESP32 or ESP32-C6

  Electrical measurement              PZEM-004T v3 or a similar isolated
                                      metering module, one per channel

  Switching                           Relay module rated for the intended
                                      load

  Local interface                     OLED display, buzzer and push
                                      button

  Device communication                Wi-Fi and MQTT

  Backend                             Python and Flask

  Database                            MySQL

  Frontend                            React.js

  Machine learning                    Scikit-learn Random Forest,
                                      compared with a threshold baseline

  Generative AI                       Generative AI API for explanations
                                      based on backend-calculated figures
  -----------------------------------------------------------------------

## 8. Machine Learning Approach

The prototype will initially use a simple power threshold for each
appliance as a baseline.

The proposed model workflow is:

1.  Collect readings while each appliance is active, in standby and off.
2.  Label the collected readings with the corresponding appliance state.
3.  Extract features such as average power, power variation, power
    factor and time of day.
4.  Train a Random Forest classifier.
5.  Compare the classifier with the threshold baseline.
6.  Evaluate on separate data-collection sessions using accuracy,
    precision and recall.

The first prototype meters each channel separately. Identifying multiple
appliances using only one whole-house sensor is outside the initial
prototype scope.

## 9. Core Calculations

**Energy consumption:**

`Energy (kWh) = Sum of [Power (W) × Time interval (hours)] ÷ 1000`

**Estimated standby cost:**

`Standby cost = Standby energy (kWh) × Tariff per unit`

**Net savings:**

`Net savings = Standby energy avoided − Energy used by PhantomPower AI`

All displayed consumption and savings values should be calculated by the
backend from stored readings. The AI assistant should explain these
values rather than generate its own figures.

## 10. Proposed Prototype and Testing Targets

The initial supervised prototype is planned for three monitored
channels. A mini home setup may use a TV, bulb, charger and fan, with
loads tested in rotation.

  -----------------------------------------------------------------------
  Test area                           Proposed success target
  ----------------------------------- -----------------------------------
  Power reading                       Within ±5% of a reference meter for
                                      loads above 5 W

  Very small standby loads            Record the smallest reliably
                                      detected load

  State classification                At least 90% accuracy on unseen
                                      sessions

  Relay response                      Under 5 seconds after a command

  Manual override                     Works even when Wi-Fi is
                                      unavailable

  Energy saving                       Compare equal periods with and
                                      without automation
  -----------------------------------------------------------------------

These are proposed targets, not achieved results. They should be
reviewed after calibration and testing.

## 11. Development Roadmap

  Week   Planned activity                      Deliverable
  ------ ------------------------------------- ----------------------
  1      Requirements and component purchase   Final parts list
  2      Sensor interfacing and calibration    Verified readings
  3      MQTT, Flask and MySQL integration     Live data storage
  4      Data collection in all three states   Labelled dataset
  5      Model training                        Evaluated classifier
  6      Relay control and safety rules        Controlled switching
  7      Dashboard and AI assistant            Working application
  8      Testing, report and demonstration     Final prototype

## 12. Safety, Privacy and Limitations

-   The prototype involves mains electricity, which can cause fatal
    electric shock or fire. Wiring and enclosure design must be checked
    by a qualified electrician or lab supervisor.
-   Do not handle, modify or connect mains-powered hardware while it is
    energised. Hardware construction and testing must be supervised by a
    qualified person.
-   Refrigerators, medical devices, routers and security equipment must
    be excluded from automatic switching.
-   Manual override must remain available, including when Wi-Fi is
    unavailable.
-   Usage data can reveal household activity. The application should use
    login protection and encrypted communication.
-   Cutting power may reset set-top boxes or interrupt computer updates.
-   Savings may be small for efficient appliances and may take time to
    recover the device cost.
-   Low standby loads require careful sensor selection and calibration
    against a reference energy meter.

## 13. Future Scope

-   Mobile application.
-   Regional-language voice support.
-   Tariff-aware electricity-saving recommendations.
-   On-device AI.
-   Certified compact smart plug.
-   Further evaluation of appliance identification using a single
    whole-house sensor.

## 14. Project Team

  Name           Role
  -------------- -------------
  Vidushi Kant   Team Leader
  Riya Kumari    Team Member
  Saumya Singh   Team Member

## 15. Current Project Status

**Stage:** Proposed design and initial planning.

The project development report defines a three-channel supervised
prototype. Hardware integration, calibration, data collection, model
evaluation and application development are planned activities. No
completed test results are claimed in this initial README.

------------------------------------------------------------------------

**Project:** PhantomPower AI\
**Tagline:** Stop Wasting Electricity You Can't See!\
**Report reference date:** 22 December 2026
