Welcome to the Danfoss-ECL-310-for-Home-Assistant wiki!

Here is the comprehensive documentation for your GitHub Wiki. It includes an **Architecture Component Diagram (ACD)** and a **Software Design Document (SDD)**.

---

# Wiki Page: Architecture & Design

## 1. Architecture Component Diagram (ACD)

This diagram illustrates how the `danfoss_ecl310` custom component integrates with the Home Assistant ecosystem and the physical device.

```mermaid
graph TD
    User[User / UI] -->|View & Control| HA_Core[Home Assistant Core]
    
    subgraph "Custom Component: danfoss_ecl310"
        ConfigFlow[Config Flow] -->|Creates| Entry[Config Entry]
        Entry -->|Initializes| Init[__init__.py]
        
        Init -->|Manages| Coord_Fast[Coordinator 30s]
        Init -->|Manages| Coord_Slow[Coordinator 600s]
        
        Coord_Fast -->|Updates| Sensors[Sensors & Binary States]
        Coord_Fast -->|Updates| Climate[Climate Entities]
        
        Climate -->|Write Action| ModbusHub[DanfossModbusHub]
        Coord_Fast -->|Read Request| ModbusHub
        Coord_Slow -->|Read Request| ModbusHub
    end
    
    subgraph "External Device"
        ModbusHub -->|TCP Port 502| ECL310[Danfoss ECL310 Controller]
    end
    
    HA_Core -->|Load Platform| Sensors
    HA_Core -->|Load Platform| Climate

```

### Component Description

* **Home Assistant Core:** The central hub that manages entities, the state machine, and the user interface.
* **Config Flow:** Handles the UI setup process, validates IP connectivity, and ensures no duplicate devices are added.
* **Coordinators (DataUpdateCoordinator):** Manage the polling intervals. We use a **30s coordinator** for operational data (temperatures, mode) and a **600s coordinator** for static settings to reduce network load.
* **DanfossModbusHub:** A robust wrapper around `pymodbus`. It handles connection management, error recovery, and compatibility differences between `pymodbus` versions (v2.x vs v3.x).
* **ECL310 Controller:** The physical device acting as the Modbus TCP Server.

---

## 2. Software Design Document (SDD)

### 1. Introduction

The **Danfoss ECL310 Integration** is designed to provide monitoring and control capabilities for Danfoss district heating controllers within Home Assistant. It utilizes the Modbus TCP protocol to read sensor data and write target temperatures.

### 2. Design Goals

* **Robustness:** The integration must handle network interruptions and Modbus exceptions without crashing the Home Assistant instance.
* **Compatibility:** It must support multiple physical devices (multi-instance) simultaneously.
* **Usability:** Setup must be possible entirely via the UI (Config Flow) without YAML editing.
* **Localization:** All user-facing text must be translatable via JSON files.

### 3. Class Design

The system is built on an Object-Oriented design pattern.

```mermaid
classDiagram
    class DanfossConfigFlow {
        +async_step_user()
        +validate_input()
    }

    class DanfossModbusHub {
        -host: str
        -port: int
        -client: AsyncModbusTcpClient
        +connect()
        +close()
        +read_register()
        +write_register()
    }

    class DanfossSensor {
        -coordinator
        -config
        -entry
        +native_value
        +device_info
    }

    class DanfossClimate {
        -coordinator
        -hub
        +target_temperature
        +async_set_temperature()
    }

    DanfossConfigFlow ..> DanfossModbusHub : Validates Connection
    DanfossSensor --> DataUpdateCoordinator : Subscribes
    DanfossClimate --> DataUpdateCoordinator : Subscribes
    DanfossClimate --> DanfossModbusHub : Writes Data

```

### 4. Detailed Component Breakdown

#### 4.1. Connectivity Layer (`modbus_client.py`)

This is the core communication layer.

* **Responsibility:** Establishes and maintains the TCP connection.
* **Error Handling:** Implements a `try-except` fallback strategy for Modbus calls. It attempts to pass arguments as keywords (`slave=`, `unit=`) and falls back to positional arguments to ensure compatibility with different library versions.
* **Data Processing:** Handles the conversion of signed 16-bit integers (converting >32767 to negative values).

#### 4.2. Configuration (`const.py`)

This file acts as the "Database" for the integration.

* **Separation of Concerns:** Logic is separated from data. To add a new sensor, developers only need to add a dictionary entry to `SENSORS_300S` in this file.
* **Grouping:** Sensors are grouped by their update interval (Fast vs. Slow) to optimize polling.

#### 4.3. Entity Management (`sensor.py` & `climate.py`)

* **Device Registry:** Every entity includes a `device_info` property linking it to the specific Config Entry ID. This groups entities under one physical device in the HA registry.
* **Unique IDs:** Generated using `{entry_id}_{sensor_key}` to allow multiple ECL310 devices on the same network without ID conflicts.
* **Safety:** Attributes are initialized using `.get()` to prevent `AttributeError` if optional configuration keys (like translation keys) are missing.

#### 4.4. Localization (`translations/`)

The integration uses Home Assistant's native translation engine.

* **Source:** `en.json` contains the source strings.
* **State Translation:** Raw Modbus values (0, 1, 2) are mapped to translation keys (e.g., `simple_on_off`, `operating_mode`) allowing the UI to display "On/Off" or "Comfort/Eco" in the user's native language.

### 5. Data Flow

1. **Polling:** The `DataUpdateCoordinator` triggers every 30 seconds.
2. **Request:** It iterates through the list of sensors defined in `const.py` and requests data via `DanfossModbusHub`.
3. **Response:** The Hub returns the raw integer value.
4. **Update:** The Coordinator stores the data in a central dictionary `data["sensor_key"]`.
5. **Notify:** The `DanfossSensor` entity notices the data update, applies scaling (e.g., * 0.01), translates the state if necessary, and pushes the state to Home Assistant.

### 6. Write Operations (Climate)

1. User changes target temperature in Lovelace UI.
2. `DanfossClimate.async_set_temperature` is called.
3. The value is converted to the Modbus format (Float * 10 -> Int).
4. `DanfossModbusHub.write_register` sends the command.
5. Upon success, the local state is updated immediately (Optimistic UI) and a refresh is requested to sync the sensor entity.