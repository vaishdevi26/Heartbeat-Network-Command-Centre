# HEARTBEAT – Hospital Network Command Centre

## Run locally
1. Extract the ZIP.
2. Open `index.html` in a modern browser.
3. Use the left navigation to open modules.
4. Use the top-right theme control for Light/Dark mode. Click the IT Admin profile to access the Sign out option (demo sign-out only).
5. On Overview or Hospital Inventory, choose **Upload Inventory** / **Upload CSV** to select a CSV file and preview up to 30 rows.
6. In Switch Port Mapping, select a port to inspect its assignment.
7. In Reports, export the supplied KIMS Nagpur SW-1 port map as CSV.

## Supported upload
The upload option currently accepts CSV files only. It previews the file locally in the browser. It does not yet import records into a persistent database or upload files to a server. XLSX support, validation/mapping, database persistence and user permissions are future backend work.

## Included KIMS Nagpur mapping
- 6th Floor, SW-1, IP 172.20.58.11
- 13 AP assignments, 10 empty ports, 2 uplinks, 1 unspecified port
- P23 -> SW-2 / P26
- P26 -> ER605 / LAN 5

## Scope
Standalone frontend prototype; Microsoft Entra ID, API/backend, PostgreSQL, live device telemetry, alert delivery and multi-user editing are not connected. The Sign out control is a UI demonstration and does not terminate a real authenticated session.
