# Release History

## v4.1.0

Release Date: 2026-12-11

### **Enhancements**

- **New Drivers and Enhancements**
  - Added support for the AB SLC 5/05 driver. 
  - The Siemens S7 driver now supports OB addresses and DWORD bit addresses. 
  - The AB 5000 driver now supports reading fixed device attributes; it can also read data directly from devices such as the E300 (bypassing the PLC). 
  - Core tags now include tag-level metadata, with optional timestamp and quality fields; these are transmitted alongside the tag data. 
  - Core tags now support an "AUTO" configuration type. Currently, this is supported by the following drivers: AB 5000, OPC UA, OPC DA, Modbus TCP, and FINS TCP/UDP.

- **Northbound Enhancements**
  - Added a new northbound application, MQTT v2, which supports flexible, custom data structure transmission—consolidating tag data, static device attributes, and device status information. 
  - Northbound nodes can now be duplicated, and specific nodes can be selected for export.

- **Other Enhancements**
  - Southbound devices now support the configuration of static, device-level attributes (e.g., geographic location, device model). 
  - Optimized process management: The `neuronex` process will no longer terminate if the `neuron` or `eKuiper` processes exit, facilitating easier maintenance and management. 
  - Frontend improvements: Multi-field sorting is now supported across several pages, including the tag list, data monitoring, device group, and northbound node subscription pages. 
  - Added support for an MQTT management channel, allowing IoT management platforms (such as ThingsNeural/Edge Manager) to manage EMQX Neuron. 
  - The built-in trial license now includes 100 free tags, increased from 30.

### **Fixes**
- Resolved an issue where write operations to an OPC UA Server (via the southbound interface) would occasionally fail.

## v3.9.5

Release Date: 2026-11-26

### Enhancements

- Driver Improvements
  - Added support for additional data points in the Brother driver, including operating status, cycle time, and total operation time.
  - Added support for writing to multiple data points in a single operation for OPC DA. 
  - Added support for Quality, Source Timestamp, and Server Timestamp attributes in OPC DA. 
- Focas file upload: Added support for file aliases and comments. 
- Rule actions can now be named and cloned. 
- Added streaming `LEAD` analysis functions and a `WHEN ... UNTIL ...` look-ahead release mechanism. 
- Added new analysis and array functions: `ACC_DISTINCT_COLLECT` and `ARRAY_POSITIONS`. 
- Added support for custom naming of Sink Actions in SQL rules.
- Security Enhancements
  - RPC disable switch: Added the `basic.disableRpc` configuration option, allowing the RPC/CLI daemon service (port 20498) to be completely disabled when remote CLI management is not required. 
  - Enhanced SSRF (Server-Side Request Forgery) protection for outbound network traffic. 
  - Strengthened path traversal defense for Image Sinks. 
  - Implemented secure SQL literal escaping for TDengine Sinks to prevent SQL injection risks. 
  - Enhanced certificate validation and transmission integrity checks for HTTPS downloads.
- Performance Optimizations
  - Optimized performance for Slice Sinks (frame streams). 
  - Added fault tolerance and retry mechanisms for rule set imports during cold starts. 
  - Reduced log noise and consolidated error messages for excessively long rules.

### Fixes

- Fixed a potential crash occurring when writing bit values ​​via Modbus.
- Added connectivity checks to the OPC UA client; resolved timeout issues during node browsing for S7-1500 PLCs.
- Resolved issues with rule start/stop operations getting stuck due to context handling in SQL Sources, Sinks, and Lookups.
- Fixed error wrapping for InfluxDB v1 Sinks.
- Fixed field pruning issues in Graph rule streams.
- Fixed a bug where MQTT v5 clients would fail to resubscribe upon reconnection in specific scenarios.
- Improved safety for concurrent rule termination; fixed a null pointer crash caused by a race condition between automatic topology exit and explicit rule stopping. - Fixed issues with starting/stopping scheduled rules in inactive windows.
- Service updates now take effect in real time.
- Implemented connection reuse for REST Sinks.
- Standardized environment variable configuration types.
- Fixed parsing issues related to unqualified references to field aliases from preceding `SELECT` statements in schema-less streams.
- Resolved various issues concerning built-in functions and type conversions.
- Scheduled rules that are manually stopped will remain in a stopped state.
- Lookup Table initialization no longer blocks when an SQL database is unavailable.
- HTTP Lookup sources now perform connection key matching before field pruning.
- Added independent output buffer protection for the compressor module.
- SQLite KV storage now supports hyphens in table names (including within Sink caches).
- REST Sink debug mode now outputs the actual, raw response body.
- Added support for metadata attributes in batch processing.
- Environment variable configurations now support values ​​containing the `=` character.
- Fixed high-precision calculation and boundary-splitting issues in certain built-in functions.

## v4.0.2

Release Date: 2026-11-13

### Enhancements

- Support for batch activation of rules: Within the Rules management of Data processing, user can activate all selected rules with a single click.

## v4.0.1

Release Date: 2026-10-23

### Enhancements

- Support for 3.x to 4.x upgrades: Automated data upgrade scripts integrated in images and installation packages.

## v4.0.0

Release Date: 2026-10-01

### Enhancements

- System Streamlining:

  - Removed the data exploration module, including the built-in Datalayers database and database-query-based data analysis: Every plant that wants history already runs a historian or a time-series database. The rules engine writes to InfluxDB, SQL databases and Redis, so the data goes where the customer already keeps it.

  - Removed the built-in Node-RED: The rules engine can do the same in SQL, which is easy to review in pull requests, diff between versions, and maintain. 

  - Removed LLM-related features, such as the AI ​​assistant and AI Q&A functions: Model inference remains unchanged. Only the LLM features were removed, as they belong in the cloud, not in a factory cabinet.

  - Removed the syslog-based log transmission feature：Metrics go to Prometheus Pushgateway and alerts to a webhook, covering Syslog's role in a format existing monitoring tools can use.

  - Optimized Docker images by removing unnecessary system dependencies：The Docker images are now leaner, with unnecessary system dependencies removed. The standard image is about a quarter of its former size, reducing patching, security reviews, and the learning curve for new engineers.

- Driver Enhancements：

  - The ADS driver now supports importing tags from TwinCAT 2 and TwinCAT 3 TPY files.

  - The Siemens driver now supports array data types.

- Added support for importing tags from and exporting tags to CSV files：Tags can be imported from a CSV file and exported to one. A tag list becomes a file you can edit in a spreadsheet, copy between instances and keep under version control.

- OPC UA tag browsing now supports search and filtering：When you browse an OPC UA server's address space, you can now search and filter the tags. On a large server, that is the difference between finding a node and scrolling for it.

### Before You Upgrade

A short checklist, in the order that matters.

- **Check whether you use anything that was removed**. Data exploration, the built-in database, the DataStorage application, Node-RED, the AI assistant or syslog forwarding. If you do, plan where that job goes before you move.

- **Change your image tag if you run models**. -extend carries the inference runtime.

- **Mount data/**. Avoid losing installed plugins after replacing the container.

- **Back up relevant files:**.In addition to the directories mentioned above, you should also back up any modified files under the `etc/` directory.

## v3.9.4

Release Date: 2026-9-11

### Enhancements

- API permission changes: the minimum required role for the following endpoints has been raised from Viewer to Admin. Only administrators can call them; viewers will no longer have access.

  - GET /api/template: configuration template export

  - GET /api/neuron/global/apps: northbound application list.

- Added array type support to the Siemens S7 driver, enabling collection and writing of array tags.

- Relaxed the Siemens S7 300/400 driver collection interval to a minimum of 30 ms for higher-frequency collection scenarios.

- Relaxed node tag naming restrictions to allow some commonly used special characters, making it easier to follow on-site naming conventions. -- **Analytic Functions** (ACC_MIN_BY, ACC_MAX_BY, ACC_MAP_AGG, ARRAY_AVG)

  - acc_min_by(value, compare_value): Cumulatively compares compare_value and returns the value associated with the smallest comparison value seen so far. If comparison values are equal, the latest event's value is returned. Supports OVER (PARTITION BY ...) and conditional accumulation.

  - acc_max_by(value, compare_value): Cumulatively compares compare_value and returns the value corresponding to the largest comparison value.

  - acc_map_agg(key, value): Cumulatively aggregates inputs into an array of key-value objects ([{"key": "...", "value": ...}]), preserving the insertion order of first-seen keys and updating existing keys with the latest value.

  - array_avg(array): Returns the average of all numeric elements in an array as a float. Null elements are ignored; returns nil if the array is nil or contains no valid numeric elements.

### Fixes

- Fixed a security issue: the API now validates and limits the maximum request body size before parsing JSON, reducing the risk from oversized requests.

- **SQL Connection Retry Behavior and IOErr Wrapping**

  - All errors returned by db.Ping() during SQL connection dial and initialization are now wrapped as errorx.IOErr (retryable errors).

  - This allows named SQL connections to automatically reconnect once a temporarily unreachable database comes online, without caching the failure permanently in the connection pool.

  - **Behavior Change Notice:**

    - Because database drivers return various errors and it is difficult to reliably distinguish recoverable network interruptions from non-recoverable credential or configuration errors, **all** db.Ping() **failures (including network timeouts, invalid passwords, permission denied, or non-existent databases) are now treated as retryable IO errors**.

    - In previous versions, non-network errors (e.g. entering the wrong password when creating an anonymous SQL connection in a rule) would immediately fail and stop the rule. With this update, rules using an anonymous SQL connection or named connection will **stay in the connecting/retrying state** instead of failing immediately.

    - If a connection fails due to mistyped credentials or non-existent databases, users can inspect the connection/rule error status and re-edit the connection configuration.

  - **Test Note**: Configure a SQL connection with an initially unreachable database URL, then start the database server, and verify that the connection recovers automatically without needing to recreate the connection or restart the rule.

  - **Regression Test Suggestion**: Recommend regression testing SQL source, SQL sink, and SQL lookup connection creation and retry flows.

 - **Fix for SQL Lexer Single-Quote Escaping**

    - Fixed an issue where the lexer failed to reset its escape state when an escaped quote appeared at the end of a single-quoted string (e.g., `SELECT 'a\'' FROM tbl`), resulting in a parsing error (`BADSTRING`).

  - **Range Validation for String-to-Integer Conversion**

    - Fixed an issue in `pkg/cast` where `ToInt8`, `ToInt16`, `ToInt32`, and `ToUint32` failed to validate range limits (underflow or overflow) during string-to-integer conversion, leading to silent truncation or wrap-around; the functions will now explicitly return an error if the value is out of range.

  - **Redirecting Startup Bootstrap Logs to Stderr**

    - Changed the output destination for bootstrap logs during the initialization phase from silent discarding to standard error (`os.Stderr`) to ensure that early-stage failures occurring before the configuration system loads (such as insufficient permissions for `kuiper.yaml`) are properly logged and displayed. 

## v3.9.3

Release Date: 2026-08-26

### Enhancements

- Added a Mazak CNC driver that collects real-time operating data from Mazak CNC machines through passive UDP listening.

- Added a Brother CNC driver that accesses Brother machining centers through the Brother NC Communication Device Protocol and collects operating data such as machine coordinates, spindle, tools, alarms, part counts, program numbers, PLC soft elements, and tool compensation.

- Enhanced the security capabilities of the northbound OPCUA Server driver by removing the built-in fixed certificate and supporting dynamic certificate generation, improving service security and flexibility.

- Expanded the OPCUA driver’s data type adaptation capabilities to support parsing and ingestion of DateTime and Localized Text array data types.

- Optimized the Allen-Bradley 5000 EtherNet/IP driver:

  - Added batch tag-writing support, allowing multiple tags to be written simultaneously through the API or neuron Sink.

  - Optimized the batch tag-reading logic so that errors when reading an individual tag have as little impact as possible on the collection results of other valid tags.

- Improved static tag data adaptation for the northbound MQTT driver. Previously, only String data was supported; support has now been expanded to common data types including Float, Bool, and Int.

## v3.9.2

Release Date: 2026-08-14

### Enhancements

- **BACnet BBMD scan**: A new BACnet BBMD scan feature is added under **System Configuration**. It can discover BACnet devices and points, and supports one-step creation of southbound drivers with grouped points, or adding selected points to existing groups.

  - Discover devices and browse tags (Devices / Address Spaces / Properties)

  - Quickly create southbound drivers, groups, and tags from discovered device tags

  - Add scanned tags to existing driver groups

- **Data processing module**: Added support for enabling or disabling individual Sinks within rules. When a certain Sink of a rule is temporarily unnecessary, users can disable it instead of deleting and recreating it. Enabled by default (equivalent to `"enable": true` if not configured). An error is returned when all Sinks are disabled.

- **NeuronHub v1.1.0**: Re-optimized frontend UI; the **OPCDA driver** adds support for tag browsing.

### Fixes

- **REST Sink OAuth template handling**: Fixed header template classification so OAuth and rule-output templates are handled independently. Each header is classified as static, OAuth-only, or rule-output-only; a single header mixing both kinds is rejected during provisioning. OAuth header templates are restricted to the five simple placeholders (`.access_token`, `.refresh_token`, `.token_type`, `.id_token`, `.expires_in`, each wrapped in double curly braces). Concurrent token refreshes (including failed attempts) are coalesced. HTTP lookup sources now acquire an initial token during connection; REST sink resend preserves the complete sink configuration.

  - Affected scope: REST sinks, HTTP pull sources, and shared HTTP lookup sources using OAuth access tokens. Configurations that previously relied on arbitrary token-response fields in REST headers must use one of the five documented OAuth field names.

- **Sink batching with dataTemplate**: Fixed sinks using both `batchSize` and `dataTemplate`, which previously failed at runtime with `unknown data type: *xsql.RawTuple`. Batching now preserves format-specific framing for JSON (comma + outer array), delimited (newlines), and URL-encoded (`&`) output.

  - Usage note: In batch mode, `dataTemplate` describes one batch element rather than the completed batch. Template authors remain responsible for producing output compatible with the configured format.

- **SQL Sink dynamic field name injection**: When `fields` is not configured, the SQL sink now rejects untrusted dynamic field names that could alter the generated SQL statement (only `[A-Za-z_][A-Za-z0-9_]*` is accepted). The affected row returns an error without writing to the database. Explicitly configured `table`, `fields`, and `keyField` identifiers remain unchanged.

  - Affected scope: SQL sinks (INSERT, UPDATE, DELETE) where result-map keys are used directly as column names.

- **Neuron Socket handling**: Fixed the Neuron source receive goroutine not exiting when its local NNG socket is closed. `mangos.ErrClosed` was previously treated as a recoverable error, waiting 1 second before retrying the already-closed socket; it now exits immediately on `ErrClosed`.

  - Affected scope: Topology shutdown/cleanup only. Active-rule reconnect behavior during runtime disconnection is unchanged.



## v3.9.1

Release Date: 2026-06-26

### Enhancements

- **UI layout**: Overall layout optimization for EMQX Neuron UI; the content area automatically adapts to fill the entire window.

- **OPC UA driver**: Added **DateTime** type support; completed error code adaptation.

- **OPC UA driver documentation**: Added and improved descriptions of security policies **Sign** / **Sign&Encrypt**.

- **Modbus TCP/RTU driver**: Added support for standard function code **0x16** for holding register batch writes.

- **Southbound driver collection**: Minimum sampling interval optimized from **100ms** to **30ms**. Custom high-frequency collection configuration is available; excessively high frequency may cause acquisition errors depending on device protocols and tag count. Contact EMQ for professional tuning solutions for high-frequency scenarios.

- **MQTT plugin**: Unified Topic prefix rule; removed the leading slash `/` from Topics.

- **Tag configuration**: Removed the maximum limit of **1000** for the tag bias attribute.

- **Tag test**: Optimized prompt text display.

- **Add Tags page optimization**: When configuration errors occur while adding tags, highlight faulty tags and display error reasons; removed pop-up display for tag description information; tag description column supports drag resizing with darker dividing line color.

### Fixes

- Fixed abnormal connection issue of the northbound MQTT plugin; improved exception log output.

- Fixed missing padding **0** for odd-length String data in the **Allen-Bradley 5000 EtherNet/IP** driver.

- Fixed failure to display alarm information in the **Fanuc Focas Ethernet** driver.

- Fixed abnormal UI display when adding subscriptions in the northbound **Kafka** plugin.

- Fixed submission error when editing a renamed tag.

- Fixed front-end error prompts not carrying index information returned by the API when adding tags.

## v3.9.0

Release Date: 2026-05-20

### Enhancements

- **Migration tool**: Supports converting acquisition configuration from **KEPServerEX (Kepware)** and **Litmus Edge** into formats importable by EMQX Neuron; use together with the official online migration tool when applicable. See the [KEPServerEX to EMQX Neuron migration guide](../configuration/driver-migration-tool/kepware-to-neuron.md) and [Litmus Edge to EMQX Neuron migration guide](../configuration/driver-migration-tool/litmus-edge-to-neuron.md).

- **Northbound driver**: Added **Kafka** northbound driver for direct integration with **Azure Fabric**.

- **OPC UA driver**: Added **OPC UA AE** (Alarms & Events) support.

- **Azure IoT Hub**: Northbound Azure IoT Hub supports **offline buffering**, temporarily retaining data during short network outages and uploading after recovery.

- **MQTT driver**: When driver status reporting is enabled, a driver status message is sent as soon as the node starts.

- **Tag configuration**: Tags support **units** and **name editing**; maximum tag **description** length increased to **256** characters; tag configuration and data monitoring views support **displaying units**.

- **Southbound connection status**: After creating a southbound driver node, connection status is shown correctly **before** any tags are configured (currently supported for **Mitsubishi 3E** and **Allen-Bradley 5000 EtherNet/IP**).

- **Standard product package**: The standard package now includes **all CNC driver plugins**.

- **Kafka Connector**: Added Kafka Connector, allowing multiple Kafka sinks to share a Kafka connection.

### Fixes

- Fixed northbound MQTT plugin data reporting issues caused by **NanoSDK**.

- Fixed abnormal UI display after EMQX Neuron license removal when **ECP** management is cancelled.

- Fixed Okta SSO authentication failure. Added mandatory `state` and `nonce` parameters to the OIDC authorization request to comply with Okta’s requirements.

- Fixed the issue where NodeRed loses connection to the server.

- Fixed the SSL connection failure issue when using MQTT protocol version 5.

- Fixed Shared Source Schema Lost on Wildcard Rule Detach. When two or more rules share a SHARED=true source (e.g., neuronStream) and both use wildcard queries (SELECT *), stopping one rule caused the remaining rule(s) to start emitting empty tuples {}. 


## v3.8.2

Release Date: 2026-07-17

### Enhancements

- **Modbus TCP/RTU driver**: Added support for writing holding register bits using function code **0x16**.

### Fixes

- Fixed **OPC UA Server** crash in Neuron when configuring a large number of nodes.

- **MQTT/SparkplugB**: CA configuration is now mandatory when TLS is enabled, preventing connections that do not actually use TLS despite TLS being enabled.

- Fixed issue where **ADS driver** device read failures could cause CPU usage to reach **100%**.

- Fixed memory anomalies in multiple modules, including stack overflow, value out-of-bounds, and memory information leakage.

- Fixed issues in the **RBAC** feature.

- Fixed sensitive information exposure in logs.

- Fixed issue where the **Node-RED** page could not be opened.

- Standardized **Okta SSO** front-end parameters; extended back-end timeout.

- Reduced the maximum process monitoring restart count from **3** to **2**.

## v3.8.1

Release Date: 2026-04-14

### Enhancements

- Optimized tag addition interaction: The tag address column now supports drag-and-drop resizing when adding tags; a pop-up reminder has been added if leaving the page without saving after adding tags.

- Optimized data monitoring interaction: On the data monitoring page, selecting a group now supports jumping to the tag list page of the corresponding group.

- Backend error code adaptation: Completed adaptation of EMQX Neuron to backend error codes.

- OPC UA Tag Browser Optimization: Use segmented loading to reduce data loading time.

- Updated deletion confirmation dialog: The unique identifier of the object to be deleted is now displayed in the deletion prompt text.

- Changed Datalayers plugin to asynchronous connection.

### Fixes

- Added timeout-based reconnection mechanism for the Siemens S7 driver to resolve connection failure issues.

- Fixed a Neuron crash caused by the Allen‑Bradley MicroLogix 1400 driver.

- Fixed the issue of disconnection on the NodeRed Flow page.

- Resolved issues related to the HTTP Push data source in EMQX Neuron 3.8.0.


## v3.8.0

Release Date: 2026-02-07

### Enhancements

- **New SNMP Driver**: Monitors and manages the status and performance of network devices such as routers, switches, and servers via the SNMP protocol. Currently, the SNMP plugin supports SNMP v2c.
    
- **New Ge Historian Driver**: Accesses GE Historian servers running on Windows through NeuronHUB. GE Historian is an industrial historical database used for storing and retrieving industrial process data.
    
- **New OPC AE Driver**: Accesses OPC AE (Alarms and Events) servers running on Windows through NeuronHUB, supporting Simple, Conditional, and Tracking event types. OPC AE is primarily used to retrieve alarm and event information from equipment.
    
- **OPC UA Driver Enhancements**:
    
    - **Data Type Extension**: Added support for the `String Array` data type.
        
    - **Browsing Performance Optimization**: Adjusted the layout of the OPC UA tag browsing page and expanded the display of namespace nodes. Added a selection counter for tags.The upper limit for exporting tags has been changed to 10,000 tags, and the upper limit for adding tags to the collection group has been changed to 1,000 tags.
        
- **Modbus Driver Enhancement**: Added mandatory validation for the Modbus address range (0–65535) during tag configuration to ensure accuracy.
    
- **Modbus TCP Simulator**: Includes a built-in Modbus TCP simulator, allowing users to perform development and testing without physical hardware.
    
- **CODESYS V3 Driver Enhancement**: The Codesys protocol now supports Chinese tags.
    
- **MQTT Driver Enhancement**: Offline data caching will be cleared when the northbound MQTT driver node is deleted or the offline data caching function is disabled.
    
- **Data Collection Function Enhancements**:
    
    - **Northbound Application Import/Export**: Supports one-click import and export of northbound application configurations.
        
    - **Tag Management System**: Both southbound drivers and northbound applications now support `Tags`, enabling device searching and querying based on these tags.
        
    - **Southbound Driver Cross-page Filtering**: Supports cross-page filtering when sorting southbound drivers by `Status` or `Connection Status`.
        
    - **Northbound Subscription Pop-up**: Added scrollbar support for the subscription pop-up window to better handle scenarios with a large number of southbound nodes.
        
    - **Tag Write Logging**: When performing tag write operations via MQTT or HTTP API, the logs now include the execution status (`Success`/`Failure`) and specific error details. Successful operations are logged as `INFO`, while failures are logged as `ERROR`.
        
- **Rule Debugging**: The backend communication protocol for the rule testing feature has been optimized from **WebSocket** to **SSE**.
    
- **AI Q&A Integration in Rule Creation**: The AI assistant is now deeply integrated with the eKuiper knowledge base, supporting natural language inquiries regarding SQL rule writing and data stream processing.
    
- **RBAC Enhancements**: Refined permission controls for the `Viewer` role across Data Analysis, Dashboard, and Application pages.
    
- **Built-in AI Features**: Added support for **Qwen** Large Language Models.
    
- **Built-in Database**: Updated the built-in time-series database **Datalayers** to version 2.3.16.
    
- **UI Style Adjustments**: The layout and UI style of Dashboard have been adjusted and optimized, and the page logo has been updated to **EMQX Neuron**.
    

### Fixes

- Fixed an issue in the InfluxDB V1 Sink where tag fields were not written successfully.
    
- Fixed an issue where the device and group appeared empty when navigating from the southbound collection group page to the Data Monitoring page.
    
- Fixed the `exit status 1: Conversion failed!` error in Video Source.
    
- Fix the duplicate scanning tag issue of WinCC OPCUA/DA Server
    
- Fix the abnormal crash issue of the SparkPlugB driver

## v3.7.2

Release Date: 2026-03-27

### Enhancements

- **Tag Write Logging**: When performing tag write operations via MQTT or HTTP API, the logs now include the execution status (Success/Failure) and specific error details. Successful operations are logged as INFO, while failures are logged as ERROR.

- **MQTT Driver Enhancement**: Offline data caching will be cleared when the northbound MQTT driver node is deleted or the offline data caching function is disabled.

- **Allen-Bradley 5000 EtherNet/IP Driver**: Added support for writing Struct String data type for CompactLogix 53xx series.

- **IEC61850-5-101 Driver**: Added support for data types with CP24 and configurable parameter length.

- **SECS GEM Driver**: Increased the maximum supported nesting level of List structures from 4 to 10.

- **Optimized interaction for Add Tags**: The tag name column now supports drag-and-drop resizing to better display long tag names.

- **REST Sink**: Support access headers for REST sink outputs.

- **Backup & Restore**: Versions 3.7.2 and later support importing exported backup file after renaming.(Versions 3.7.1 and earlier do not support importing backup files after renaming.)

### Fixes

- Fixed the detection logic for invalid tag reading when the OPC UA Update Mode is set to Read or Subscribe, and added automatic reconnection to the OPC UA Server and tag reading.

- Fixed the issue of duplicate Node entries in the OPC UA Tag Browser function.

- Fixed the OPC UA Tag Browser function to only filter out Method nodes.

- Integrated the latest version of the MQTT SDK, optimized the blocking issue of the QoS 2 message mechanism, and fixed the disconnection from the MQTT Broker caused by large message transmission (excessive tags in a single collection group).

- Fixed a crash issue in the Sparkplug B driver caused by triggering rebirth.

- Fixed the problem where users with the Viewer role could not access the Data Monitoring page.

- Fixed incorrect permission issues for users with the Viewer role on pages such as Data Analysis and Dashboard.

## v3.7.1

Release Date: 2025-12-24

### Enhancements

- Enhanced **BACnet BBMD** functionality

- Optimized **OPC UA** tag browser feature: Added a caching mechanism for scenarios where the **OPC UA Server** hosts a large number of data points, enabling efficient data loading

- Upgraded **OPC UA** tag browser feature to support automatic filtering of incompatible data point types

- **IEC 61850** driver now adds support for the `unicodestring255` data type

- **S7 300/400** driver now adds support for the `char array` data type

- Optimized **EMQX Neuron** installation and configuration: Adjusted the default value of the operating system parameter `net.unix.max_dgram_qlen` to 1024, improving system performance in scenarios with high device connection volumes (This feature applies only to the installation package deployment method. For **EMQX Neuron** deployed in container mode, this parameter can be modified manually on the host machine)

- Optimized rule operation interaction: Added a **Loading** state to operation buttons when a rule is in stopped status, preventing repeated consecutive operations

- The certificates uploaded in the configuration items support the deletion operation.

### Fixes

- Fixed the occasional crash issue caused by the **NNG Bug** in the **ADS** protocol

- Fixed the issue where no data could be received after the driver disconnected in the **OPC UA** driver subscription mode

- Fixed **Docker** image security vulnerabilities: Upgraded the base image of the **EMQX Neuron** image `neuronex:3.7.1` from `python:3.13.2-slim` to `python:3.13.9-slim` to address security scanning vulnerabilities caused by built-in libraries of the base image; upgraded the **Golang** standard library used by **EMQX Neuron** from `1.23.3` to `1.23.8`

- Fixed the issue where no results were output in the rule testing feature

- Fixed the issues related to `access token` and `refresh token` in **OAuth** authentication of the **REST sink** configuration items

- Changed the built-in default **JWT** key pair to be dynamically generated each time **EMQX Neuron** starts, which is used to generate `token` after successful login with username and password. Meanwhile, upgraded the **JWT Golang** library used by the project from `v3.2` to `v5`

## v3.7.0

Release Date: 2025-10-29

### Enhancements

- New Northbound OPC UA Server Plugin

  - This plugin supports mapping southbound collected data tags to the OPC UA address space and offers flexible security policy configuration, username/password authentication, and comprehensive certificate management capabilities.

- Driver Capability Enhancements

  - Beckhoff ADS Driver: Now supports bulk creation of data points by importing TPY files, simplifying the configuration process.

  - CNC Driver: Added a feature to import a built-in data tag table, helping users quickly configure and start data collection for CNC equipment.

  - SparkplugB Driver: Supports two data reporting formats: Tag and Alias.

- Northbound Application Subscription

  - Optimized the interaction for Northbound applications subscribing to Southbound groups. Subscribed groups are now clearly identified, preventing duplicate subscriptions.

- Multi-Source Data Access

  - Httppull Source: Supports a status feature similar to the SQL Source.

  - MQTT Source: Supports subscribing to multiple Topics using a comma-separated list (e.g., topic1,topic2).

- Plugin and File Downloads

  - Extensions -> Portable Plugins page: Added support for downloading portable plugins.

  - Configuration -> Files Management page: Added support for file download.

- Dashboard Features

  - Import and Export: New dashboard import and export functionality. Users can export the entire dashboard configuration (including all Panels and queries) as a JSON file, facilitating migration, backup, and sharing between different EMQX Neuron instances.

  - New Chart Types: To meet diverse monitoring needs, three new chart types have been added to the dashboard:

    - Gauge: For a direct, single-value representation of an instant metric.

    - Stat (Statistical Trend Graph): For displaying the latest value of a single metric along with its concise trend.

    - Pie: For showing the proportion and distribution of different categories of data.

  - Table Merging Function: Table type Panels now support adding multiple SQL queries and displaying the combined results in a single table for easy cross-data source comparison and analysis.

- AI Operations Assistant

  - A new AI Q&A Assistant has been added, integrated with the EMQX Neuron operation and maintenance knowledge base. It provides expert guidance and answers on product configuration, feature usage, and troubleshooting through natural language interaction, helping users quickly identify problems, obtain solutions, and improve O&M efficiency.

- Logging System Optimization

  - Added a global log level configuration for Neuron, defaulting to Notice to reduce overall log output volume.

  - Individual Southbound drivers still retain the ability to set an independent log level. This setting will override the global configuration, allowing users to perform fine-grained diagnostics on specific drivers without affecting the system's overall log output.

- Others

  - Optimized the content display style on the System Info page.

  - Upgraded the built-in Datalayers version to 2.3.11.

## v3.6.5

Release Date: 2026-04-24

### Enhancements

- **Observability**: Added observability capabilities to shared connections in the data processing module.
- **Logging**: Added connection pool logs for better troubleshooting.
  
### Fixes

- Fixed a difficult-to-reproduce race condition where sub-topologies or rules using shared connections could hang during specific connection error scenarios.
- Fixed Kafka Sink Transport Resource Leak: Resolved an issue where the Kafka sink's underlying transport goroutines (specifically the discover goroutine) were not being terminated when a rule was stopped. This was caused by the kafka-go writer not automatically closing external transport connections. Kafka Sink now explicitly calls CloseIdleConnections() to ensure all resources are properly freed.



## v3.6.4

Release Date: 2026-03-19

### Enhancements

- **Tag Write Logging**: When performing tag write operations via MQTT or HTTP API, the logs now include the execution status (`Success`/`Failure`) and specific error details. Successful operations are logged as `INFO`, while failures are logged as `ERROR`.

- **MQTT Driver Enhancement**: Offline data caching will be cleared when the northbound MQTT driver node is deleted or the offline data caching function is disabled.

- **Allen-Bradley 5000 EtherNet/IP Driver**: Added support for writing Struct String data type for CompactLogix 53xx series.

- **IEC61850-5-101 Driver**: Added support for data types with CP24 and configurable parameter length.

### Fixes

- Fixed the detection logic for invalid tag reading when the OPC UA Update Mode is set to Read or Subscribe, and added automatic reconnection to the OPC UA Server and tag reading.

- Fixed the issue of duplicate Node entries in the OPC UA Tag Browser function.

- Fixed the OPC UA Tag Browser function to only filter out Method nodes.

- Fixed the issue where the OPC UA Subscription Task Timestamp overflowed, causing the task update to fail.

- Integrated the latest version of the MQTT SDK, optimized the blocking issue of the QoS 2 message mechanism, and fixed the disconnection from the MQTT Broker caused by large message transmission (excessive tags in a single collection group).

## v3.6.3

Release Date: 2025-12-9

### Enhancements

- Enhanced **BACnet BBMD** functionality

- Upgraded **OPC UA** Tag browser function, with support for automatic filtering of incompatible data tag types

- **IEC 61850** driver has added support for `unicodestring255` data type

- **Sparkplug B** driver: Supported two data reporting formats, namely **Tag** and **Alias**

- **Siemens S7 ISO on TCP for S7-300/400** driver: Added support for the `Char Array` data type

### Fixes

- Fixed the occasional crash issue of the **ADS** protocol caused by NNG bugs

- Fixed the issue where no data could be received after the driver disconnected in the **OPC UA** driver's subscription mode

- Fix the issue where error messages are not reported properly when values are incorrect in the OPCUA driver subscription mode. If you need to disable this error reporting, you can set the environment variable `NEURON_SUB_FILTER_ERROR = 1`

## v3.6.2

Release Date: 2025-09-26

### Enhancements

- **Adjusted glibc version requirement for EMQX Neuron**: Supports the following operating systems: CentOS 8.0 and above, Ubuntu 20.04 and above, Debian 11 and above. (This is a new support for CentOS 8.0 compared to version 3.6.1).
- **OPC UA Driver**: Supports the collection of complex nested extend object and extend object array types.

- **Agent Management Functionality**: Uses MQTT channel as the management channel to report EMQX Neuron status information.

- **Optimized Rule Tags Functionality**: The interaction logic for adding and modifying tags has been simplified.

- **The requireAck configuration item** is added to the Sink to introduce a synchronous Ack mechanism for the Python Sink plugin.

### Fixes

- **AI Data Analysis Function**: Resolved an issue where the AI data analysis function would hang during the "Parse User Intention" step.

## v3.6.1

Release Date: 2025-07-31

### Enhancements

- Added support for AWS S3 as a file rolling action (file hook).
- Rules now support binding tags. The rule page allows filtering rules by searching for tags.
- The `emqx/neuronex:3.6.1-ai` image supports both x86 and arm64 system architectures, so there is no need to use `emqx/neuronex:3.6.1-ai-arm64` separately for ARM architecture systems.
- Optimized the UI for AI data analytics features.
- For custom streams created by portable plugins, the type name will now be displayed (previously shown as blank).
- When installing a portable plugin, its configuration file is now synchronized to the `/opt/neuronex/data/` directory.
- Added a timeout mechanism when stopping rules. When stopping a rule containing a portable plugin, if the plugin fails to shut down gracefully within the specified time, the rule will be forcefully terminated to prevent the system from hanging.
- Improved the data processing module to properly report error messages from the Datalayers database when SQL execution fails.
- Optimized certain name descriptions in the UI.

### Fixes

- Fixed an issue where the Northbound Websocket plugin was consuming excessive CPU.
- Fixed an issue where EMQX Neuron did not exit properly after the Neuron process terminated.
- Fixed an issue that occurred when setting the TTL immediately after enabling the data storage feature on the system configuration page.
- Fixed support for rule QoS in the SQL Source.


## v3.6.0

Release Date: 2025-06-11

### Enhancements

- **Integrated Time Series Data Storage**

  - Package Integration: EMQX Neuron now includes packaged integration of Datalayers time series database, supporting multiple installation package formats including deb, rpm, zip, docker, etc. Datalayers does not start with EMQX Neuron by default; users can enable it as needed in system configuration.

  - Automatic Initialization: After enabling the Datalayers service for the first time, EMQX Neuron will automatically create the required neuronex database and corresponding data type tables (neuron_int, neuron_float, neuron_bool, neuron_string).

  - Configuration and Management: Users can configure enabling or disabling Datalayers storage and TTL (data retention period) on the system configuration page, and view its running status (Running/Stopped), runtime duration, storage space usage, and other information on the system information page.

  - DataStorage Northbound Plugin

    - Supports gRPC batch writing of data to Datalayers.

    - Application configuration (such as IP, port) can be modified and used for external Datalayers storage mode.

    - Array type data collection tags are stored as strings.

    - Provides data caching and discarding mechanisms for high data throughput scenarios.

  - Data Statistics and Logs: Provides data statistics detail page for data storage scenarios, displays write error information, and supports downloading data storage logs.

- **Data Query and Analysis** (this page has been removed)

  - Unified Entry: The new "Data Analysis" page integrates data browsing, SQL query, and result display functions.

  - Tree Directory Structure: The left side displays drivers, collection groups, and tag information with storage enabled in a clear tree structure, showing the data types (Int, Float, Bool, String) stored in the database for each tag.

    - Supports refresh and tag name search.

    - Provides SQL query examples such as Query Column, Query Period, Query Max for data tag by default.

    - Supports AI Query combined with LLM, allowing users to input query requirements in natural language and receive complex SQL query results from LLM.

  - Smart SQL Input Area

    - Provides SQL keyword hints, syntax highlighting, and line number display.

    - Supports single SQL query execution.

    - Only accepts query-type SQL, does not support create, insert, delete, and other operations.

  - Result Display Area

    - Each SQL query result is displayed in this area in table or chart format.

    - Table Display: Shows query results by default.

    - Chart Display: If results contain timestamps, supports chart display of data.

      - Supports two chart types: line chart and bar chart.

      - Supports chart zooming, downloading.

- **AI Data Analysis Assistant** (this page has been removed)

  - UI Entry: Integrated in the AI data analysis button on the "Data Analysis" page, as well as AI Query in tag operation items.

  - AI Interaction Box

    - Default Page: Provides guidance prompts, informing users that EMQX Neuron stores data by data type in separate tables (neuron_float, neuron_int, neuron_bool, neuron_string), and suggests users provide tag names and data types. Provides clickable query examples to quickly start analysis.

    - Tag AI Query: Automatically obtains tag names and corresponding data tables (such as neuron_float, tag='tag1') from UI context and pre-fills them into the AI dialog box.

  - AI Data Analysis Output

    - Main goal is to help users generate correct SQL for complex data analysis.

    - When SQL execution fails, LLM can intelligently analyze errors and use tools for multi-round iterative correction until generating successfully executable SQL queries.

    - Due to LLM context token limitations, currently does not send all SQL query results to LLM for complete data analysis.

  - Configuration and Management

    - Users can configure enabling or disabling AI Agent service on the system configuration page, and view AI Agent running status (Running/Stopped), runtime duration, and other information on the system information page.

    - On the System Configuration -> AI Model Configuration page, users need to configure and enable AI models to use AI data analysis and AI plugin writing functions.

  - In EMQX Neuron 3.6.0, the Docker images emqx/neuronex:3.6.0-ai and emqx/neuronex:3.6.0-ai-arm64 include Python dependency libraries required for LLM operation by default, allowing users to use this feature directly. When using deb, rpm, zip, or other Docker images, users need to manually configure Python dependency libraries before using EMQX Neuron AI features. Current versions use the standard image; see AI-generated Python Plugin.

- **Dashboard** (this page has been removed)

  - Main Page: Lists existing dashboards, supports search, pagination, create, edit, copy, delete, enter, and other operations.

  - Inside Dashboard

    - Time Range Selector: Supports preset time ranges (Last 1 minute, 1 hour, 1 day, etc.) and custom time periods.

    - Refresh Mechanism: Supports manual refresh and setting automatic refresh intervals (e.g., 30s, 1m, etc.).

    - Add Panel

      - Supports adding panels, configurable panel name, chart type (Line, Bar, Stat, Table), semantic type/unit (e.g., °C, displayed on chart).

      - SQL Query

        - Each panel can contain one or more queries. Note: Table type only supports one query.

        - Supports enabling/disabling "SQL query uses $timeFilter variable".

        - When enabled: User SQL must include $timeFilter field, backend will replace it with current dashboard selected time range for efficient querying.

        - When disabled: EMQX Neuron will automatically append dashboard time range to current user input SQL statement before executing SQL query.

        - If $timeFilter is enabled but missing in SQL, error prompt will be displayed.

      - Alias By: Specify alias display for each query result curve. Specifying alias requires current SQL query result to contain only timestamp and one value column.

      - Supports adding multiple queries in one panel, each query corresponds to one curve in the chart.

    - Panel Configuration

      - Supports editing, copying, deleting panels.

      - Supports dragging panels on dashboard to adjust size and position.

      - Supports curve filtering (click legend to show/hide corresponding curves).

      - Dashboard uses grid system for alignment.

- **Node-RED Integration** (this page has been removed)

  - In EMQX Neuron 3.6.0, the Docker images `emqx/neuronex:3.6.0-ai` and `emqx/neuronex:3.6.0-ai-arm64` include Node-RED v4.0.9 by default. Users can enable Node-RED service as needed in the application list (disabled by default).

  - Supports pushing data to Node-RED through northbound `Websocket` applications and data processing module `REST Sink` for data processing.

- NeuronHUB Software (upgraded version of NeuOPC): NeuronHUB integrates multiple data collection plugins that depend on Windows environment for conversion collection (including OPCDA, Syntec CNC, and Mitsubishi CNC), and introduces License management functionality for OPCDA plugin.

- SparkplugB application adds support for static tags.

- Southbound devices support filtering driver nodes based on Status and Connection Status, and sorting driver nodes based on Status, Connection Status, and Delay Time.

- Northbound application page supports filtering application nodes based on Status and Connection Status, and sorting application nodes based on Status and Connection Status.

- Northbound application add subscription page supports inputting keywords to search southbound drivers and collection groups.

- BACnet/IP driver supports tag scanning functionality.

- OPCUA, DNP3, Siemens S7 drivers support tracing functionality.

- Data processing module adds Kafka Source.

- Data processing module adds WebSocket Source.

### Changes

- From EMQX Neuron v3.6.0, SparkplugB plugin only sets the `name` attribute of metric in `NBIRTH` and `DBIRTH` messages, and does not carry the `name` attribute in subsequent `NDATA`, `DDATA`, `NCMD`, and `DCMD` messages, only using `alias` to identify metrics, which may affect existing systems and integrations.

## v3.5.5

Release Date: 2026-01-07

### Enhancements

- **OPC UA** driver now adds support for complex nested `struct` types

- Enhanced **BACnet BBMD** functionality

- Upgraded **OPC UA** tag browser feature to support automatic filtering of incompatible data point types

- **IEC 61850** driver now adds support for the `mmstring` data type

- **S7 300/400** driver now adds support for the `char array` data type

### Fixes

- Fixed the issue where no data could be received after the driver disconnected in the **OPC UA** driver subscription mode

- Fixed the crash issue caused by modifying `group name` in **OPC UA** nodes

- Fixed the abnormal leakage issue of connection file descriptor (`connection fd`)

## v3.5.4

Release Date: 2025-07-16

### Enhancements

- **Northbound Subscription**:

  - Added support for **selecting all** and **deselecting all** collection groups.

  - When filtering collection groups by a keyword, "select all" will now only select the filtered collection groups.

- **Southbound Driver Page**:

  - Supports retaining selected drivers from previous pages after pagination.

  - When some drivers are already selected and then filtered by plugin type or keyword, the filtered-out drivers will remain selected.

  - Exporting the driver JSON configuration will include all selected drivers, even those filtered out.

  - Similar to the **Southbound Driver page**, the Southbound Device **Group List** page and the **Tag List** page have also been optimized with the same "retain selection after pagination" and "maintain selection after filtering" features.

- **Data Collection Module (Neuron Core Code) Optimization**:

  - Optimized the Neuron core code in the data collection module to **improve collection performance** and **optimize memory usage** when a single collection group has a large number of data points.

### Fixes

- Fixed an issue where the lag function's default value did not take effect when using four parameters.
- Fixed an issue where rules using the lag function reported errors when QoS was configured.
- Fixed an issue where the source end of a shared stream did not participate in checkpointing when QoS (Quality of Service) was configured for shared stream checkpoints.
- Fixed an error that occurred when sending special data in shared streams with multiple rules.
- Fixed an issue where random empty data might appear when there are two shared stream rules and one of them selects more data.
- Fixed a random state exception issue that might occur after shared stream rule updates, which is more easily triggered when two shared stream rules are updated simultaneously.
- Fixed a rule state management issue where attempting to start a rule that was already stopping would cause the rule to enter an infinite loop.
- Fixed an issue where specific time formats failed to parse.
- Fixed an issue where running rules could not receive data after a Portable source plugin hot update.
- Fixed issues with the display and calculation of incremental window metrics.
- Fixed an issue where portable plugins could not start due to a missing `pynng.so` file.


## v3.5.3

Release Date: 2025-06-24

### Enhancements

- Modbus TCP/RTU driver Double/Int64/Uint64 data types support full byte order configuration
- Allen-Bradley 5000 EtherNet/IP driver adapts to single-tag read services of other AB PLC models
- Print Monitor process logs to EMQX Neuron log files

### Fixes

- Fixed the problem of abnormal exit when multiple northbound drivers subscribe to a southbound driver at the same time
- Fixed the problem that EMQX Neuron did not exit normally when the Neuron process exited

## v3.5.2

Release Date: 2025-05-22

### Enhancements

- The OPCUA driver supports the subscription mode, and a new configuration item is added: Update mode. By configuring the Subscribe mode, it supports obtaining server data through the OPCUA standard subscription interface. Through this mode, the server data can be obtained in real time.
- SparkplugB application has a new configuration item: Group Path, which supports configuring whether the tag is spliced ​​with the collection group name.
- SparkplugB application supports offline caching.
- When there are many rules, optimize and reduce the memory usage when creating rules
- Limit and optimize cache data of trace function

### Fixes

- Fix the problem of downloading the driver log when the driver node name is in Chinese
- Fix the problem of no data caused by updating rule of the shared stream
- Fix the problem of occasional update failure of the Portable plugin
- Fix the problem of monitoring the write event of File Source and ignoring empty files
- Fixed the problem that trace function reports an error after Dataprocessing node is manually closed
- Fixed the problem that rule reports an error "cannot parse JSON" after trace function is enabled
- Fixed the problem that Span splicing is wrong when northbound MQTT and DataProcessing are traced at the same time

### Changes

- The interface for downloading the driver log has been changed to /api/log/neuron?node=node_name

## v3.5.1

Release Date: 2025-04-18

### Enhancements

- Added new feature: AI Generate Python Function(only supported by Docker image `emqx/neuronex:3.5.1-ai` and `emqx/neuronex:3.5.1-ai-amd64`), please refer to [Document](/en/emqx-neuron/v3.5/best-practise/llm-portable-plugin.html) for details.
- Data processing engine configuration supports enabling indicator collection and downloading  indicator logs, please refer to [Document](../admin/sys-configuration.md#enable-metrics-collection) for details.
- DLT645-2007 Added support for signed integer data types
- Mitsubishi 3E extended support for string length to 256
- Siemens S7 driver supports WSTRING data type

### Fixes

- Fixed OPCUA driver successfully writes data to some third-party OPC servers but returns an error code
- Fixed OPCUA driver would get stuck when executing operations in some cases
- SparkplugB write tag adapts to the newly added is_value_in_range series of rules in the core
- Fixed the get_keyed_state function always returns nil when the default value is not passed
- Fixed attribute error after rule restart
- Fixed Kafka sink batch is not sent when it is 0
- Fixed manually shutting down the rule to change the state twice
- Fixed the MQTT v5 dynamic attribute does not change
- Fixed the panic problem when the Portable plugin fails


## v3.5.0

Release Date: 2025-02-25

### Enhancements

- Added new southbound driver: KND CNC driver  
- Added new southbound driver: Mitsubishi 4E  
- MQTT driver supports customizable data upload formats 
- MQTT driver supports a new data reporting format: ECP-format
- MQTT driver supports parameter configuration for reporting tag error code  
- IEC61850 driver updates:  
  - Supports three reporting modes: general interrogation, scheduled interval reporting, and data change reporting  
  - Supports CID file import (automatically generates tags for sp and sg type)  
  - Adjusted data reporting format, with each tag including timestamp and quality fields  
- Northbound application supports configuration of static tags  
- OPC UA driver supports extended object type  
- OPC UA driver supports BIT data type  
- OPC UA driver optimizes tag browser functionality, allowing directly scanned OPC UA Server tags to be added to southbound group  
- ModbusTCP driver supports configuration of primary and backup ModbusTCP Servers  
- FINS TCP/UDP driver adds a parameter to configure the maximum number of bytes read at once  
- Video data source adds video format and encoding configuration options  
- Data processing functionality supports ONNX plugin integration  
- SQL editor supports keyword suggestions  
- MQTT Sink supports MQTT version 5 and includes tracing functionality  
- File data source adds support for raw type data  
- Rule functionality adds support for incremental window calculation  
- Rule general configuration supports SendNilField configuration  
- Timeout for external function calls in rules is configurable  
- License page supports license reset

### Fixes

- Fix the display error of the CNC License on the license page.
- Fix the abnormal export issue of the backup function.

## v3.4.5

Release Date: 2025-03-20

### Fixes

- Writing a float value like "121.0" through EMQX Neuron API to OPCUA Server fails, while values like 120.9 or 121.1 work correctly.

## v3.4.4

Release Date: 2025-03-12

### Enhancements

- FINS TCP/UDP optimized read size
- Modbus driver data processing optimization
- SparkplugB write tag adaption neuron core rule
- Data processing module adds sync cache metrics

### Fixes

- Fix CNC License display abnormality
- Fix SparkplugB node DBIRTH trigger incorrect issue after startup
- Fix SparkplugB NDEATH and DDEATH trigger incorrect issue
- Fix DLT645 driver crash issue
- Fix FINS TCP/UDP driver crash issue
- Fix sink bufferLength configuration not taking effect
- Fix last_agg_hit_time() not updating value when used alone in having
- Fix change deletion connection rule failure text, clearly indicate that there is a rule in use
- Fix sink omitEmpty property not taking effect when send single, non-nil but no data

## v3.4.3

Release Date: 2025-01-02

### Enhancements

- Refine OPCUA driver error code 10007-10027, indicating that the tag quality is in bad state
- Mitsubishi 3E and Mewtocol drivers support trace function

### Fixes

- Fix the timeout error caused by importing tags exceeding the license limit
- Fix the OPCUA driver maxAge parameter setting is too large, causing individual OPCUA Servers to not refresh data.
- Fix the OPCUA driver Array type tag write empty array, reporting an error tag type mismatch
- Fix the Modbus driver response duplication problem
- Fix the Mewtocol driver tag merging error
- Fix security scan related vulnerability issues
- Fix the problem that file sink ignoreEndline is easy to cause confusion when it is large
- Solve the problem that the shared stream stops some rules and causes the buffer of the remaining running rules to be full
- Solve the problem that when slidingWindow(ss, 5, 10) triggers to obtain the previous and next data, the timer unit error makes it difficult to trigger
- Delete the log on the SQL source hot path to prevent high CPU during high throughput
- Fix the sink cache initialization problem to prevent the disk cache from being loaded incorrectly
- After configuring to close the log, no console or other logs will be output
- TLS certificate initialization, configure skip secure verify to still perform certificate parsing
- Solve the error handling problem of parallel nodes (codec, encryption and other attributes), the error is reflected in metrics and prints logs
- Solve the problem that REST sink dynamic headers are only parsed once
- REST sink "No connection" error is identified as a recoverable error (if resend is configured, the resend process will be entered)
- Adjust the sqlite version and fix the arm v7 deployment error


## v3.4.2

Release Date: 2024-12-03

### Enhancements

- OPCUA driver supports reading BIT type
- OPCUA supports array type reading and writing
- MQTT driver relaxes port restrictions
- Modbus RTU/TCP driver supports tracing
- SRTP driver optimizes timeout processing
- Siemens S7 driver supports string array reading and writing
- SparkplugB supports ddeath after southbound driver disconnection and dbirth after reconnection
- Tag list page displays group name
- Kafka sink supports compression configuration
- Httppull source supports configuration of access header
- Neuron no longer sends errors continuously after the connection is disconnected. It only sends once when connected to disconnection, and does not send when reconnection fails to prevent excessive log/exception
- Duration related configurations are migrated at startup, for example, cacheTTL numbers are automatically migrated to duration strings
- Conf configures key verification to prevent XSS attacks
- Neuron Sink supports calling multi-tag write API

### Fixes

- fixed decimal verification failed
- OPCUA driver reads Kepserver and intermittent data expires
- When MQTT reports data in tags-format, the transferPrecision field appears incorrectly
- Fixed the writing problem of String type tag with decimal configuration
- SQL Source supports reading Null fields
- Data source page translation error
- Occasional connection status lock acquisition problem, NPE may occur
- Clear status after shared stream configuration fails
- Fixed Kafka sink, key/headers dynamic template attribute ineffective problem

## v3.4.1

Release Date: 2024-10-31

### Fixes
- Fix neuronStream buffer overflow error
- Fix the error that the neuronStream data could not be obtained during rule debugging
- Support parameter sendError in rule options
- Fixed the error when ECP manage EMQX Neuron with https enabled

## v3.4.0

Release Date: 2024-10-24

### Enhancements

- Added southbound driver DNP 3.0
- Added southbound driver HollySys Modbus TCP
- Added southbound driver HollySys Modbus RTU
- Added southbound driver Allen-Bradley 5000 EtherNet/IP
- Added southbound driver Allen-Bradley DF1
- MQTT driver supports reporting southbound driver status to MQTT topics
- MQTT driver supports MQTT 5.0 version
- Focas driver PMC read optimization
- DLT645 driver supports reading data from address area 05
- ModbusTCP and Inovance Modbus TCP drivers added parameter `Check Header`
- ModbusTCP and ModbusRTU drivers support device degradation
- Southbound driver and northbound application pages support pagination display of node information
- Added environment variable `NEURON_SUB_FILTER_ERROR` and configuration parameter `sub_filter_error`, which can configure `Subscribe` attributes to only detect normally reported values
- Data processing module adds connection management function, supporting configuration of MQTT and SQL connectors, with automatic reconnection support
- File source supports reading CIME files in the power industry
- Split source/sink operators
- Added rule statistics indicators
- Rule running indicators can still be viewed after the rule is stopped
- Portable plugin adds status and error information display
- Supports complete backup and recovery of EMQX Neuron
- UI supports password hiding
- Supports choosing whether to start the data processing engine when starting EMQX Neuron
- EMQX Neuron supports HTTPS API
- Supports modifying the admin password and Viewer account in the configuration file `neuronex.yaml`
- Parameters in the configuration file `neuronex.yaml` support mapping for use as environment variables
- Added OpenTelemetry tracing function, supporting the following features:
  - API and downstream MQTT control command tracing
  - Data collection link tracing
  - Rule calculation link tracing
- Supports outputting logs to the console via environment variables
- The time-related configuration items of the data processing module now use the go duration string format
- Add judgment conditions when deleting a Source, and the Source referenced by the rule cannot be deleted
- SQL Source no longer supports reading null data


### Fixes
- Fixed the issue of reading data errors in the Panasonic Mewtocol driver
- Adjusted Docker installation package system parameter `net.unix.max_dgram_qlen` = 1024
- Fix SQL source scan for some column type for different databases
- Window accomodate time shift back
- Fix metrics for batch operator
- Fix csv format output to avoid e-notation for float
- Operand nil in an operation always return nil (e.g. a + b, if a == nil, result is nil)
- Fix random memory source failure when restarting rule
- Fix log rotate count when logs rotate too much
- Neuron connection remove size limit (may drop when payload is bigger than 1MB)

## v3.3.3

Release Date: 2024-10-22

### Enhancements
- DLT645 driver supports reading data from address area 05
- SparkplugB supports southbound driver disconnection ddeath, and reconnection after dbirth
- SparkplugB supports ndeath for device power failure

### Fixes
- Fixed the issue of reading data errors in the Panasonic Mewtocol driver
- Fixed the issue of reading Decimal type data errors in SQL source

## v3.3.2

Release Date: 2024-09-02

### Enhancements
- Southbound device and northbound application pages support driver paging and total number display.
- Source and rule action support custom source and sink types in portable plugins.
- Delete offline cache data when delete MQTT node.
- Optimize the disk usage of EMQX Neuron docker image.

### Fixes
- Fixed Mitsubishi 3E plugin reading incorrect value of bit tag.
- Fixed Mitsubishi plugin filter unexpected reponse.
- Fixed the problem of duplicate names in fields of rule action.
- Fixed the front-end prompt error of Modbus TCP plugin Check Header parameter.
- Fixed the problem that the prompt information of file source Columns parameter was not fully displayed.
- Fixed the invalid source type filtering function on the source configuration key page.
- Fixed the problem that the portable plugin customized source and configuration group page displayed incomplete information.
- Fixed BatchOp metric: calculate time batch outputs
- Fixed BatchOp metrics: do not calculate empty time batch outputs

## v3.3.1

Release Date: 2024-07-31

### Enhancements
- Focas driver PMC reading optimization
- Data monitoring page optimization
- Optimize data collection core module log
- Add dataField and Field fields to action property configuration items
- File source supports cime file type
- When logging into EMQX Neuron for the first time, the browser language is used as the default language
- Tag subscribe attribute, triggers subscribe to report data only when normal data changes.

### Fixes
- Dataprocessing node communication error after EMQX Neuron starts
- Southbound driver imports API, and the error caused by importing points exceeding the license limit
- When northbound application contains Chinese, garbled characters appear in the downloaded log file
- The style of the drop-down multi-select input box on the action page is messy
- Fix the ECP update portable plugin package is invalid
- Fix some issues with the single sign-on function
- Fix the problem of REST Sink when the Content-type is application/vnd.microsoft.servicebus.json

## v3.3.0

Release Date: 2024-06-24

### Enhancements

- Added Modbus ASCII southbound driver
- Added XINJE Modbus RTU southbound driver
- Added Codesys V3 southbound driver
- Added IEC 60870-5-101 southbound driver
- Added IEC 60870-5-102 southbound driver
- Added IEC 60870-5-103 southbound driver
- Added AWS IOT northbound application
- Added Azure IOT northbound application
- OPCUA driver supports data tag discovery
- OPCUA driver supports localizedtext data type
- IEC 61850 driver supports asynchronous read and write
- IEC 60870-5-104 driver adjusted to standard version, and supports providing private - customized version
- DLT645 supports multi-data reading
- Supports uploading CNC files
- Data tag supports offset
- Support tag test when adding data tags (currently only supports Modbus TCP driver)
- Data monitoring page supports filtering to display only error tags
- Data monitoring page supports tags paging display
- Optimize decimal display of floating data tags
- Add CAN Source
- Support for Javascript custom functions
- Add Image Sink
- Neuron Sink supports writing multiple tags in data template
- Data source redis, influxdb v1/v2 support connection test
- Add RBAC user management, support two roles of administrator and viewer
- Support network connection test
- Support display of system CPU and memory load
- Optimize SQL Source parameter configuration
- Optimize time display on rule status page
- Optimize SSO function
- Optimize MQTT Northbound applications generate default clientid and topic
- In the default configuration of rule retry, the delay is changed to 5000ms, and the - multiplier is changed to 1
- Add some rules SQL usage examples
- Support custom hiding of left and top menu bars

### Fixes

- Fix the growth of ekuiper log after EMQX Neuron Log Level is set to debug
- Fix the names of southbound drivers, resulting in configuration export errors
- Fix the tag descriptions that all become the last edited content when adding multiple tags
- Fix the problem of inaccurate statistics of southbound driver nodes
- Fix the driver exception caused by modbus batch writing tags

## v3.2.2

Release Date: 2024-06-28

### Enhancements
- Inovance Modbus supports coil area merge reading and writing
- Optimize Siemens S7 driver performance
- Optimize neuron core module log
- Display of floating point data, remove invalid suffixes
- In the default configuration of rule retry, the delay is changed to 5000ms, and the - multiplier is changed to 1

### Fixes
- opc ua cannot correctly connect to the third-party opc server
- Inaccurate display of group tags in driver statistics
- Issuing wrong configuration causes neuron to exit
- Too many "tag not changed" logs
- Issue of inconsistency between rule status and import configuration after rule import
- Using non-existent httppull lookuptable address, the rule still runs normally
- Kafka sink writes to multiple partitions when the same key pub is used
- Add multiple points at one time, and when adding descriptions, all become the last edited content.
- After the northbound application is stopped, the trans_data_message statistical indicator does not return to 0
- Incorrect display of floating point numbers on the data monitoring page


## v3.2.1

Release Date: 2024-04-26

### Enhancements
- Focas driver supports more function
- SECS/GEM driver tag resolution to specific values
- Inovance Modbus driver supports collecting TIME and DATA_AND_TIME data types
- Siemens S7 driver supports collecting DATA_AND_TIME data type
- Modbus driver configuration items support configuration endian
- Modbus driver configuration items support configuring the starting address 0 or 1
- Added file upload function
- Optimize the creation page of northbound node
- Optimize sources,  extensions and configuration pages
- The default log collection level is adjusted to error
- Add some SQL examples
- When creating a rule, generate a random Rule ID
- When copying drivers and rules, a default name is generated
- Adjust the operation position of rule status statistics
- On the southbound driver data statistics page, the timestamp of the collection error information is displayed as local time.
- Remove clock check for trial license
- EMQX Neuron server optimizes 100-continue response
- MQTT sink password is hidden and not displayed

### Fixes
- Fixed the issue where after the rules are imported, the page needs to be refreshed to see the new rules.
- Fixed the issue where the portable plugin list display is empty and the list interface returns data.
- Fixed data template multi-line display error during rule testing.
- Fixed the problem that the portable plugin re-upload function is invalid.
- Fixed the issue where influxdb v2 line protocol selects true and submits sink error.
- Fixed the issue where OPCUA driver bool value would fail when writing false.
- Fixed OPCUA driver, memory growth problem.
- Fixed cli reset password function.
- Fixed ECP managed EMQX Neuron by agent being unable to use the log monitoring function


## v3.2.0

Release Date: 2024-03-18

### Enhancements

- Added MTConnect southbound driver.
- Added Siemens MPI southbound driver.
- Added Heidenhain CNC southbound driver.
- Added import and export functionality for southbound driver.
- Added data processing Kafka Sink.
- Added support for calling third-party AI algorithm services.
- Added southbound driver replication.
- Added Single Sign-On (SSO) support.
- Added agent connection to ECP platform.
- Added support for `Array` type in OPCUA driver.
- Optimized asynchronous read/write performance in OPCUA driver.
- Inovance Modbus TCP driver supports AM series and AC series medium-sized PLCs.
- Added function features to Focas driver.
- Added support for `wstring` type in S7 driver.
- Enhanced data collection plugin update, replacement, and deletion functionality.
- MQTT, SQL, Kafka Source/Sink support for connection testing.
- Source and Sink configurations support direct import of certificate files.
- Redesigned and optimized UI pages.
- Optimized southbound driver creation page.
- Optimized rule debugging page.
- Optimized data statistics page for drivers and rules.
- Optimized data processing Sink configuration page.
- Enhanced search and query functionality for multiple UI pages.
- UI supports downloading portable plugin examples.
- Optimized Dump file generation.
- Adjusted built-in license functionality; data processing functionality is available, but rules will stop after 60 minutes.
- Removed southbound driver template functionality.

### Fixes

- Fixed an issue where the default timeout for Mitsubishi drivers was too short, causing abnormal disconnection when the data volume was large.
- Fixed an issue where the .so file and .json file did not match when uploading plugins.
- Fixed an issue where the connection status of Mitsubishi PLC 3E was inaccurate.
- Fixed an issue where spaces and carriage returns were transmitted to the backend in rule debugging data templates.

## v3.1.2

Release Date: 2024-03-06

### Enhancements
- Increased the data tag name length limit to 128 bits.
- Added support for single-point and multi-point reading and writing in the Inovance Modbus TCP driver's I address area.
- Modified the default byte order in the Inovance Modbus TCP driver to match with the device.
- Enhanced OPC UA asynchronous read and write performance.
- Added support for Q/M named address input specification in the S7 driver.

### Fixes
- Fixed abnormal disconnection issue in the Mitsubishi driver when handling large amounts of data.
- Fixed error 3008 in the 104 protocol.
- Addressed the problem of excessive dump file generation.


## v3.1.1

Release Date: 2024-01-12

### Enhancements

- Added Redis source.
- Optimized the log monitoring page.
- Implemented password change validation to ensure old and new passwords cannot be the same.
- Added filter search and pagination for the North Apps page and North Group List page.
- Stored ECP related data (liveness, syslog, password) into SQLite.
- Set the `runImmediately` option to `true` by default when creating a rule.

### Bug Fixes

- Fixed SQL database password validation error.
- Fixed node/group display error in Data Monitoring page.
- Fixed error that occurred when creating rules while rule testing is in progress.
- Fixed hexadecimal writing data tag error.
- Fixed TLS certificates validation error.
- Fixed rule exception for multiple operators.
- Fixed syslog body validation.
- Fixed eKuiper liveness check when setting log level.
- Fixed liveness report to ECP not working except reboot EMQX Neuron.



## v3.1.0

Release Date: 2023-12-22

### Enhancements
- Support for Centos 7, Ubuntu 18.04 and Debian-10 operating systems

- Support for ARM V7

- Support for RPM and DEB installation

- Support for Inovance Modbus TCP southbound driver

- Support for HOSTLINK southbound driver

- Support for adding and replacing southbound and northbound drivers

- The driver template adds the Interval field of group

- New source in the data processing module: HTTP Pull, HTTP Push, SQL, File, Video, Simulator

- New sink in the data processing module: REST, SQL, InfluxDB V1, InfluxDB V2, File

- Added rule testing function

- Optimize Add Sink page

- Optimize rule options UI and Sink configuration UI

- Optimize the configuration process between data collection and data processing modules

- EMQX Neuron logs, metrics, alarms support docking with ECP

- Add log monitoring 

- Support for downloading single southbound and northbound driver log

- Support for downloading data processing module log

- Support for starting and stopping data processing module

- UI displays system architecture information

- Support for command line to reset login password

- Optimize EMQX Neuron storage directory


## v3.0.1

Release Date: 2023-11-3

### Enhancements

- Added configuration function to limit the size and quantity of log files.

- Added the function of modifying the log level, and added the log configuration function on the page.

- Added password restrictions when changing passwords on the UI page.


### Fixes

- Fixed log-related issues such as garbled logs and format errors.



## v3.0.0

Release Date: 2023-10-24

### Enhancements

- Realize functional integration of data collection and data stream processing

- Added unified authentication service

- Added unified API

- Added support for syslog service (Support syslog server)

- Added support for yaml format configuration files

- Added support for environment variables and command line settings to run

- Added support for large-scale hardware bundling license distribution

- Added floating license

- Optimize front-end display


