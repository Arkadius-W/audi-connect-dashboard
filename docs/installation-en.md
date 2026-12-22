# Installation · English

Independent, unofficial community project. Open dashboard-generator-en.html for the English generator and dashboard export. Select your language before entering data. Changing language opens a fresh generator. The generator is a standalone local HTML file. No web server, account login or network connection is required to generate YAML.

## Setup

1. Use Home Assistant with [Audi Connect](https://github.com/audiconnect/audi_connect_ha) or compatible entities and [button-card 7.x](https://github.com/custom-cards/button-card) loaded as a dashboard resource. This package does not install dependencies.
2. Open dashboard-generator-en.html. **Load example** loads fictional data. **Reset** clears the form. Use actual entity IDs from Settings → Devices & services → Entities. Use a single vehicle per dashboard. Only **Battery level** (battery percent) and **Range** (range in km) are required. The generator checks syntax only.
3. Enable optional sections with **Include**. Omit unsupported fields. Prefer a separate profile number for the charge target. Only select the intended vehicle refresh button. IDs, names, units and feature support vary by vehicle and region.
4. Keep the embedded AI-generated illustration of a fictional blue SUV coupé or place a sanitized image in Home Assistant's www directory and enter a path such as /local/car.png. Avoid spaces and private metadata. Files under /local/ may be accessible without authentication.
5. Select **Download YAML** to download or **Copy** to copy. Create a new empty dashboard with its own address. Paste the entire export in its raw configuration editor. Back up any existing configuration first. Compare readings against the vehicle app before enabling controls.

## Reproduce the sample layout

Enable overview, charging, climate, vehicle status, warnings and location. Enter all three overview fields. The optional refresh button makes the timestamp actionable. The thermometer opens climate details unless remote commands are explicitly enabled. The generator always displays fictional readings and inert controls. Replace every demo ID. The exported dashboard uses live entities. The embedded WebP requires no separate upload. Custom images are shown only inside Home Assistant. For best results use a transparent front view. Navigation expects a normal dashboard URL with a dedicated path.

## Optional fields

- **Overview** adds mileage in km, a timestamp and a binary plug state.
- **Charging** displays kW, minutes, active target percent, mode and an optional number entity. Choose a slider-mode profile target. Changing the slider directly affects the profile.
- **Climate** uses a climate entity in °C, remaining minutes and optional phase. The extra start/stop button requires heat_cool and support for temperature setting, turn on and turn off. It asks for confirmation. Native thermostat controls can act immediately.
- **Vehicle status** uses binary sensors and remaining service distance in km and days. **Warnings** uses a numeric count and optional texts or warnings attributes.
- **Location** enables a map for one device tracker and an optional position timestamp. Data may be stale. Map services may receive tile requests. **Refresh** requests new vehicle data directly and may consume API quota.

## Optional notification

Copy blueprints/maintenance-warning.yaml into your Home Assistant configuration directory under blueprints/automation/community_ev/. Reload automations, create an automation from the blueprint and select both remaining service sensors. Give it a distinct name. Match its thresholds to the generator. Run the automation actions once to check the initial state.

A persistent Home Assistant notification appears when either limit is reached, including equality. Defaults are 1,000 km or 14 days. The automation evaluates state changes, startup and automation reload. Missing readings do not clear a warning. Both readings must exceed their limits to clear it. No mobile push service is used.

## Privacy and rollback

Do not enter passwords, PINs, vehicle identifiers or private addresses. Only redistribute the original unconfigured package. Your exported file, images and clipboard may contain personal data. Restrict dashboard access to trusted users. Verify failed requests directly with the vehicle before retrying. To roll back, disable the separate automation, dismiss any remaining notification and restore the old dashboard. Vehicle settings already applied are not reverted.
