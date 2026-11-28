## Core Modules – Detailed Functional Explanation

### 1. Overview Dashboard

The Overview Dashboard acts as the central control panel of the HEARTBEAT Network Command Centre. It provides IT administrators with a consolidated view of hospital IT infrastructure and operational activities.

**Purpose:**
To give the IT team a single place to review infrastructure information without navigating through multiple individual modules.

**Functional Areas:**
- **Infrastructure Overview:** Displays a summary of registered hospital IT assets and infrastructure records.
- **Device Status:** Provides a visual overview of available device status information.
- **Network Overview:** Helps administrators review network infrastructure information and connectivity documentation.
- **Operational Activities:** Provides visibility into recorded IT activities and infrastructure updates.
- **Quick Navigation:** Provides access to inventory, monitoring, switch mapping, logs, transfers, replacements, and reports.

**Operational Benefit:** Helps IT administrators understand the overall infrastructure status and identify areas requiring attention.

### 2. Hospital Inventory Management

The Hospital Inventory module maintains a centralized record of IT hardware and network equipment deployed across hospital facilities.

**Purpose:**
To maintain accurate asset information, simplify asset identification, and support infrastructure audits.

**Functional Areas:**
- **Asset Registration:** Records asset names, asset IDs, categories, models, and serial numbers.
- **Network Information:** Maintains IP addresses, MAC addresses, and other available network identifiers.
- **Location Management:** Records the hospital, building, floor, department, and installation location of each asset.
- **Vendor Information:** Maintains manufacturer, vendor, and equipment details.
- **Asset Identification:** Helps IT teams identify devices using their unique asset details.
- **Inventory Review:** Supports reviewing and validating registered assets.
- **Inventory Export:** Allows available inventory records to be exported for documentation and audit purposes.

**Operational Benefit:** Provides a structured asset register and improves accountability for hospital IT equipment.

### 3. Switch Port Mapping

The Switch Port Mapping module maintains detailed documentation of network switch ports and their connected devices.

**Purpose:**
To help network administrators identify port assignments, connected equipment, uplinks, and unused switch ports.

**Functional Areas:**
- **Switch Identification:** Maintains switch name, model, IP address, location, and identification details.
- **Port-Level Mapping:** Displays individual switch ports and their assigned connections.
- **Connected Device Details:** Records connected access points and other network equipment.
- **Uplink Identification:** Identifies ports used for connections to upstream switches, routers, or other network infrastructure.
- **Unused Port Identification:** Helps identify ports marked as available or unused.
- **Port Documentation:** Maintains a reference of port assignments for troubleshooting and network maintenance.
- **Switch-Level Organization:** Supports reviewing port information switch by switch.

**Operational Benefit:** Reduces the time required to identify network connections and investigate connectivity issues.

### 4. Device Monitoring

The Device Monitoring module provides a centralized interface for reviewing registered infrastructure devices and their available monitoring information.

**Purpose:**
To improve visibility of network and IT equipment and help administrators identify devices that may require investigation.

**Functional Areas:**
- **Device Overview:** Displays registered devices and their available identification information.
- **Status Visibility:** Presents available device status indicators.
- **Device Identification:** Helps administrators locate equipment using device names, IP addresses, or other recorded identifiers.
- **Monitoring Review:** Provides a place to review device-related monitoring information.
- **Issue Identification:** Helps the IT team identify devices requiring attention based on the available status information.
- **Maintenance Support:** Supports investigation and follow-up of device-related issues.

**Operational Benefit:** Helps centralize device information and supports systematic infrastructure monitoring.

*Note: Actual live status detection requires integration with device APIs, network controllers, or monitoring services.*

### 5. Device Transfers

The Device Transfers module manages the movement of IT assets between different hospital locations.

**Purpose:**
To maintain traceability whenever equipment is moved from one department, floor, building, or hospital location to another.

**Functional Areas:**
- **Asset Selection:** Identifies the asset being transferred using its asset ID or serial number.
- **Source Location:** Records the original hospital, department, floor, or installation location.
- **Destination Location:** Records the new assigned location.
- **Transfer Documentation:** Maintains the details of the transfer for future reference.
- **Asset Location Updates:** Supports updating the recorded location after a transfer is completed.
- **Transfer History:** Provides a reference for previously recorded asset movements.

**Operational Benefit:** Improves asset traceability and prevents confusion about equipment deployment locations.

### 6. Replacements Management

The Replacements module maintains records of IT equipment that has been replaced or requires replacement.

**Purpose:**
To document hardware replacement activities and maintain the history of asset changes.

**Functional Areas:**
- **Replacement Identification:** Records the original asset requiring replacement.
- **Issue Documentation:** Captures the reason for replacement, such as hardware failure, damage, or upgrade requirements.
- **Replacement Asset Details:** Records the new device's asset ID, model, serial number, and other available details.
- **Location Information:** Maintains the location where the replacement was performed.
- **Replacement History:** Provides a reference to previous replacement activities.
- **Asset Record Updates:** Supports updating inventory information to reflect the replacement.

**Operational Benefit:** Helps maintain accurate hardware records and provides traceability for replacement activities.

### 7. Network Topology

The Network Topology module provides a visual representation of hospital network infrastructure and the relationships between network components.

**Purpose:**
To help network administrators understand how the hospital's network infrastructure is organized and interconnected.

**Functional Areas:**
- **Network Component Identification:** Represents routers, switches, access points, and other documented network components.
- **Connectivity Representation:** Shows documented relationships and connections between network devices.
- **Infrastructure Hierarchy:** Helps understand upstream and downstream network relationships.
- **Network Segmentation:** Supports documenting different network sections and infrastructure groups.
- **Topology Review:** Helps administrators understand the network layout during troubleshooting and maintenance.
- **Infrastructure Documentation:** Provides a visual reference for network planning and future expansion.

**Operational Benefit:** Makes network infrastructure easier to understand, document, and troubleshoot.

### 8. Hospital Logs

The Hospital Logs module maintains operational records related to hospital IT infrastructure and network activities.

**Purpose:**
To provide a centralized record of IT events, operational issues, and infrastructure-related activities.

**Functional Areas:**
- **Log Recording:** Maintains records of infrastructure-related events and activities.
- **Incident Documentation:** Records reported technical issues and relevant details.
- **Severity Classification:** Organizes available logs based on severity levels.
- **Search and Filtering:** Helps administrators locate specific records using available search and filtering options.
- **Event Review:** Supports reviewing historical operational information.
- **Troubleshooting Reference:** Helps IT teams refer to previous incidents and recorded activities.

**Operational Benefit:** Improves operational visibility and supports troubleshooting through structured historical records.

### 9. Reports & Analytics

The Reports module provides structured information from the available inventory, network documentation, device records, and operational logs.

**Purpose:**
To help IT administrators review infrastructure information and prepare reports for operational reviews and management discussions.

**Functional Areas:**
- **Inventory Reports:** Provides structured information about registered hospital IT assets.
- **Network Reports:** Supports reviewing documented switches, ports, and network infrastructure.
- **Device Reports:** Provides available device information and status records.
- **Transfer Reports:** Maintains a reference of recorded asset movements.
- **Replacement Reports:** Provides records of hardware replacement activities.
- **Operational Reports:** Supports reviewing available hospital IT logs and incidents.
- **Data Export:** Allows supported reports and records to be downloaded for further analysis.

**Operational Benefit:** Supports infrastructure audits, asset reviews, operational reporting, and IT management decisions.

---

## End-to-End IT Operations Workflow

HEARTBEAT brings different IT infrastructure activities together into one operational workflow:

1. **Register:** Add hospital IT assets and network equipment to the inventory.
2. **Document:** Record switch details, port assignments, IP addresses, and network connections.
3. **Monitor:** Review available device monitoring information and status indicators.
4. **Manage:** Track device transfers and hardware replacement activities.
5. **Record:** Maintain operational logs and incident information.
6. **Analyze:** Review infrastructure information and generate reports.
7. **Maintain:** Use the documented information to support troubleshooting, audits, and infrastructure planning.

## Overall Project Objective

HEARTBEAT aims to provide hospital IT teams with a centralized platform for managing network infrastructure, IT assets, device information, operational activities, and technical documentation.

The objective is to improve infrastructure visibility, asset accountability, network documentation, and day-to-day IT operations across hospital facilities.

## Current Implementation Status

The current version is a frontend prototype containing dashboard views and demonstration workflows. Live network telemetry, automated monitoring, backend processing, database persistence, and enterprise authentication require further integration and implementation.
