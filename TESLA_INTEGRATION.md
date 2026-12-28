# Tesla Fleet Integration — Home Assistant Setup Guide

_Last updated: 2026-03-01 | For Snug Life Farm HA instance_

## Overview

Home Assistant 2024.2+ ships with an **official Tesla Fleet integration** (`tesla_fleet`) built-in — no HACS or third-party repos required. It uses Tesla's official Fleet API with OAuth2.

---

## Prerequisites

1. **Tesla account** with at least one vehicle
2. **Tesla Developer account** at [developer.tesla.com](https://developer.tesla.com)
3. **HA accessible via HTTPS** for production OAuth (localhost works for local testing)

---

## Step 1: Register a Tesla Developer Application

1. Go to [developer.tesla.com](https://developer.tesla.com) → **Applications → Create Application**
2. Fill in:
   - **Application Name:** Snug Life HA (or anything)
   - **Application Description:** Home Assistant local instance
   - **Allowed Origin URLs:** `http://localhost:8123` (add your external URL if using one)
   - **Allowed Redirect URIs:** `http://localhost:8123/auth/external/callback`
3. Save. Note your **Client ID** and **Client Secret**.

---

## Step 2: Add Integration in Home Assistant UI

1. Go to **Settings → Devices & Services → Add Integration**
2. Search for **"Tesla Fleet"** and select it
3. Enter your **Client ID** from step 1
4. You'll be redirected to Tesla's OAuth login page
5. Log in with your Tesla account and authorize
6. HA will discover your vehicles and energy products

---

## Step 3: What Entities You'll Get

For each Tesla vehicle:

| Entity | Type | Description |
|--------|------|-------------|
| `sensor.tesla_battery` | Sensor | Battery level (%) |
| `sensor.tesla_range` | Sensor | Estimated range (mi) |
| `binary_sensor.tesla_charging` | Binary | Currently charging? |
| `sensor.tesla_charge_rate` | Sensor | kW charging rate |
| `sensor.tesla_charge_limit` | Sensor | Charge limit set (%) |
| `device_tracker.tesla_location` | Tracker | GPS location |
| `climate.tesla_hvac` | Climate | Cabin temperature + HVAC |
| `lock.tesla_door` | Lock | Door lock/unlock |
| `binary_sensor.tesla_doors` | Binary | Doors open/closed |
| `button.tesla_horn` | Button | Honk horn |
| `button.tesla_flash_lights` | Button | Flash lights |
| `switch.tesla_sentry_mode` | Switch | Sentry mode on/off |
| `switch.tesla_defrost` | Switch | Defrost (front/rear) |

For **Powerwall/Solar** (if applicable):
- Grid import/export sensors
- Battery charge level
- Solar production watts

---

## Step 4: Useful Automations

```yaml
# Notify when charging complete
automation:
  - alias: "Tesla charging complete"
    trigger:
      platform: state
      entity_id: sensor.tesla_charge_limit
    condition:
      condition: template
      value_template: "{{ states('sensor.tesla_battery') | int >= states('sensor.tesla_charge_limit') | int }}"
    action:
      service: notify.mobile_app
      data:
        message: "Tesla is fully charged ({{ states('sensor.tesla_battery') }}%)"
```

---

## Alternative: HACS Tessie Integration

If the official Fleet API has issues (rate limits, requires public HTTPS endpoint), consider [Tessie](https://tessie.com/) as a proxy:
- `hacs_url: https://github.com/raman325/ha-tessie`
- Tessie handles Tesla API polling; HA gets data via Tessie's API
- Costs ~$5/month but very reliable

---

## Troubleshooting

- **OAuth redirect fails:** Ensure the redirect URI in your Tesla developer app exactly matches `http://YOUR-HA-URL/auth/external/callback`
- **Car appears unavailable:** Tesla Fleet API only works when the car is awake. HA may show "unavailable" when the car is sleeping to preserve battery.
- **Rate limits:** Tesla limits polling. HA's integration respects this automatically; don't add extra polling automations.
- **No HTTPS?** For local-only use, `http://localhost:8123` as both origin and redirect works fine.

---

## Status

- [ ] Tesla Developer app registered
- [ ] Client ID + Secret saved to `secrets.yaml`
- [ ] Integration added via HA UI
- [ ] Vehicles discovered
- [ ] Automations configured
