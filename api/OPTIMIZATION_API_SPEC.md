# Day-Ahead Optimization API Specification

**Version:** 1.5 (API 1.5; hosted server 1.5.4, investment client 1.5.5)
**Last Updated:** 2026-11-30
**Status:** Draft

> **Hosted service scope (since the 2026-09-11 release of server 1.5.2).** The hosted optimization service is
> investment-only. It accepts only investment API keys (`inv_*`; any other key format is rejected
> with HTTP 401) and serves `POST /api/v1/jobs/device-planning` plus the job status, result and
> cancel endpoints (sections 3.2-3.5) and `GET /health`. The operational contract in this document
> -- `POST /api/v1/jobs/optimal-bidding`, ancillary services, locked reservations, market forecasts,
> opportunity costs and 15-minute resolution -- is kept for reference only and is not served by the
> hosted service; a device-planning request that carries a non-null value for any of those fields is
> rejected. Some inputs are accepted but not applied by the hosted service (see the note in 2.2.1).
> Python users should start from the investment client documentation (`site-calc-investment`).

## 1. Overview

### 1.1 Purpose

This API provides optimization services for energy site management, focusing on:
1. **Optimal Bidding**: Generate multi-step bid curves for day-ahead (DA) spot market and ancillary services (aFRR, mFRR)
2. **Device Planning**: Create operational schedules for site devices given market commitments and locked ancillary service reservations

### 1.2 Technology Stack

- **Framework**: FastAPI (Python)
- **Pattern**: Asynchronous job-based execution
- **Compression**: gzip (automatic, transparent to clients)
- **Format**: JSON (REST)
- **Base URL**: `/api/v1/`

### 1.3 Key Features

- 15-minute or 1-hour resolution (96 or 24 intervals per day)
- **Operational clients**: Up to 296 intervals (~3 days at 15-min resolution)
- **Investment clients**: Up to 100,000 intervals (~11 years at 1-hour resolution)
- Multi-step bid curves with optimal price-quantity discretizationn
- Device-specific ancillary service capabilities (operational clients only)
- Flexible constraint modeling (can_run, must_run, power ranges) -- not applied by the hosted service, see 2.2.1
- Expected profit maximization
- **Multi-site optimization**: Multiple sites can be optimized together in a single request (the hosted service merges them into one site, see 2.7)

### 1.4 Authentication

*To be specified* - Placeholder for API key, OAuth2, or other authentication mechanism.

### 1.5 Client Types and Capabilities

The API supports two client types with different capabilities based on their use cases:

| Feature | Operational Client | Investment Client |
|---------|-------------------|-------------------|
| **Max Intervals** | 296 (3 days @ 15-min) | 100,000 (~11 years @ 1-hour) |
| **Resolution** | 15-min or 1-hour | 1-hour only |
| **Endpoints** | `/optimal-bidding`, `/device-planning` | `/device-planning` only* |
| **ANS Optimization** | ✅ Yes | ❌ No |
| **Binary Variables** | ✅ Yes (CHP on/off) | ✅ Honoured as sent (not relaxed automatically; see section 1.5.2) |
| **Timeout** | 300 seconds (5 min) | 3600 seconds (60 min) |
| **Use Case** | Day-ahead bidding, short-term dispatch | Capacity planning, investment ROI |

*The hosted service serves investment clients only and has no `/optimal-bidding` endpoint (see the scope note at the top). The operational column is reference material.

#### 1.5.1 Authentication and Client Identification

Client type is identified via API key prefix:
- **Operational clients**: API key starts with `op_` (e.g., `op_1234567890abcdef`)
- **Investment clients**: API key starts with `inv_` (e.g., `inv_9876543210fedcba`)

Example authentication header:
```
Authorization: Bearer op_1234567890abcdef
```

#### 1.5.2 Feature Restrictions by Client Type

**Operational Clients:**
- Can optimize ancillary services (aFRR, mFRR)
- Support both 15-minute and 1-hour resolution
- Maximum 296 intervals per optimization
- Access to all endpoints

**Investment Clients:**
- Cannot optimize ancillary services (field must be omitted)
- Only 1-hour resolution supported
- Maximum 100,000 intervals per optimization
- Access to `/device-planning` endpoint only
- On/off decisions are not relaxed automatically. A CHP with `is_binary: true` (the default when the property is omitted from the JSON) runs on/off, and an `exclusive_with` pair (2.3.8) always enforces its import-or-export rule. Send `is_binary: false` for a modulating CHP; the Python investment client sends `false` unless told otherwise.

## 2. Core Data Models

### 2.1 Time Series Representation

All time-varying data uses explicit period boundaries:

```json
{
  "period_start": "2025-11-06T00:00:00+01:00",
  "period_end": "2025-11-06T00:15:00+01:00",
  "resolution": "15min",
  "values": [30.0, 32.5, 28.0, ...]
}
```

**Notes:**
- Timestamps use ISO 8601 format with an explicit UTC offset (`Z`, `+00:00`, `+01:00`, ...). Naive timestamps are rejected. The offset identifies the instant only; it never selects a calendar. Local calendars come from `timespan.timezone` (2.1.1).
- `resolution` is for check (derived from start/end and array length)
- Array length determines actual resolution

#### 2.1.1 Planning Timezone (`timespan.timezone`, server 1.5.3+)

The request `timespan` carries the horizon and the IANA timezone whose local calendar the optimization uses:

```json
{
  "timespan": {
    "period_start": "2027-01-01T00:00:00+01:00",  // Inclusive; aware ISO 8601
    "period_end": "2028-01-01T00:00:00+01:00",    // Exclusive; aware ISO 8601
    "resolution": "1h",                           // "1h" ("1hour" is accepted as an alias)
    "timezone": "Europe/Prague"                   // IANA name of the planning calendar
  }
}
```

Rules:

- `timezone` must be a valid IANA name (for example `Europe/Prague`, `Europe/Berlin`, `UTC`). An invalid name is rejected at submission.
- With `timezone` set, an endpoint in UTC (`Z` or `+00:00`) is always accepted. Any other offset must be the offset the zone actually uses at that instant; otherwise the request is rejected. This also rejects local times that do not exist (the hour skipped when clocks go forward).
- The horizon must be positive, a whole number of hourly intervals, and at most 100,000 intervals. Every per-interval array (prices, profiles, schedules) has one value per elapsed hour, so a local day containing a clock change has 23 or 25 values.
- The planning timezone sets the calendar-month boundaries of the default `monthly_fixed` SOC policy and of `decomposed` solves (3.2.1), and the `calendar_month` / `calendar_year` billing periods of capacity reservations (2.3.11) that do not set their own `timezone`. It does not change the fixed 8760-hour model years used by `degradation_yearly` and by the annual buckets of `investment_metrics`; both count from `period_start`.
- With `timezone` set, a capacity reservation may set its own `timezone` only if that zone produces the same `calendar_month` / `calendar_year` boundaries as the planning timezone over the requested horizon (for example `Europe/Berlin` with `Europe/Prague`). An incompatible reservation timezone is rejected at submission with HTTP 400; no calendar is changed silently. Requests without `timezone` skip this check.
- **Omitting `timezone` (or sending `null`) is deprecated.** The request is still accepted, but SOC and decomposition calendars use UTC (the pre-1.5.3 behaviour), the submission response `message` carries a deprecation notice, and the result reports `timezone_source: "legacy_utc"`. Endpoints must still be aware, positive and aligned. Servers older than 1.5.3 ignore the field entirely and use UTC month boundaries for SOC and decomposition.
- **Capability check.** A server that implements this contract lists `planning_timezone` in the `features` array of `GET /health` (3.6). The Python investment client 1.5.5 refuses to submit a job unless that feature is present. Check the feature, not the version number.
- The server records the timezone rules it validated the request with. If those rules change before the job executes (for example a retry after a server upgrade), the job fails with `TRANSLATION_ERROR` instead of reinterpreting the calendar; submit the request again.

Results echo the planning calendar in a top-level `timespan` object (2.7). Results stored by servers older than 1.5.3 have no `timespan` object.

### 2.2 Device Schema (Nested Structure)

All devices follow this base structure:

```json
{
  "name": "string",           // Unique device identifier
  "type": "string",           // Device type: "battery", "chp", "heat_accumulator", etc.
  "properties": {},           // Type-specific properties (see device types below)
  "schedule": {},             // Operational schedule constraints (optional)
  "ancillary_services": {}    // Ancillary service capabilities (optional)
}
```

#### 2.2.1 Schedule Constraints

The `schedule` object defines when and how a flexible device can operate:

```json
{
  "schedule": {
    // Runtime constraints (all optional)
    "min_continuous_run_hours": 2.0,      // Minimum runtime once started
    "max_continuous_run_hours": 12.0,     // Maximum continuous operation
    "max_hours_per_day": 18.5,            // Total hours per day (can be fractional)
    "max_starts_per_day": 3,              // Maximum number of startups
    "min_downtime_hours": 1.0,            // Minimum off time between runs

    // Binary availability arrays (96 values for 15-min resolution)
    "can_run": [0, 0, 0, 1, 1, 1, ...],   // 0=cannot run, 1=can run (optional, null=always available)
    "must_run": [0, 0, 0, 0, 1, 1, ...],  // 1=must run (optional, null=no forced operation)

    // Power ranges when must_run=1 (96 values, optional)
    "min_power": [0, 0, 0, 0, 2.0, 2.5, ...],  // Minimum power when must_run=1 (MW)
    "max_power": [0, 0, 0, 0, 5.0, 5.0, ...]   // Maximum power when must_run=1 (MW)
  }
}
```

**Notes:**
- All time-based arrays have 96 values (15-minute resolution) or 24 values (1-hour resolution)
- `can_run` and `must_run` are binary (0 or 1)
- `can_run` and `must_run` must be consistent for all periods (i.e., must_run=1 implies can_run=1)
- If `must_run=1` for a period, device must operate within `[min_power, max_power]` range
- If both `can_run` and `must_run` are null, device is fully flexible

> **Hosted service: schedule constraints are not applied.** The hosted investment service accepts a `schedule` object and checks the lengths of its arrays (HTTP 400 on a mismatch), but it does not apply `can_run`, `must_run`, `min_power`, `max_power` or the run-hour and start limits to the optimization. A plan may therefore violate them without any error. The same holds for the site-level `constraints` object, the CHP `min_power` property and `optimization_config.objective`. Model availability with the device ratings and profiles instead.

#### 2.2.2 Ancillary Services

**⚠️ OPERATIONAL CLIENTS ONLY** - Investment clients must omit this field.

The `ancillary_services` object defines capabilities for frequency regulation markets:

```json
{
  "ancillary_services": {
    "afrr_plus": {
      "can_provide": [0, 0, 1, 1, 1, 0],         // Binary (0/1), 6 values (4-hour blocks)
      "expected_activation_profit": [50.0, 52.0, 48.0, ...] // EUR/MWh, 6 values (4-hour blocks)
    },
    "afrr_minus": {
      "can_provide": [1, 1, 1, 1, 1, 1],
      "expected_activation_profit": [45.0, 47.0, 43.0, ...]
    },
    "mfrr_plus": {
      "can_provide": [0, 0, 0, 0, 0, 0],
      "expected_activation_profit": null  // Can be null if can_provide is all zeros
    },
    "mfrr_minus": null  // Entire service can be null if not applicable
  }
}
```

**Notes:**
- `can_provide`: 6 values for 4-hour blocks (00-04, 04-08, 08-12, 12-16, 16-20, 20-24)
- `expected_activation_profit`: 6 values (4-hour blocks) (EUR/MW/h activation profit when reserved)
- Services: `afrr_plus`, `afrr_minus`, `mfrr_plus`, `mfrr_minus`
- Only devices capable of providing ancillary services need this object

**Investment Client Restriction:**

Investment clients will receive a validation error if this field is present:

```json
{
  "error": {
    "code": "forbidden_feature",
    "message": "Ancillary services not available for investment clients",
    "field": "devices[0].ancillary_services"
  }
}
```

### 2.3 Device Types

#### 2.3.1 Battery

```json
{
  "name": "Battery1",
  "type": "battery",

  "properties": {
    "capacity": 10.0,          // Energy capacity (MWh)
    "max_power": 5.0,          // Power rating (MW) for charge/discharge
    "efficiency": 0.90,        // Round-trip efficiency (0-1)
    "initial_soc": 0.5,        // Initial state of charge (0-1)
    "initial_soc_basis": "default",     // Optional (1.5): "default" | "built_capacity" (see Opening Stock)

    // Optional: SOC anchoring for long-horizon optimization (pass indices OR a cadence, not both)
    "soc_anchor_interval_hours": 4320,  // Force SOC to target every N hours (e.g., 4320 = 6 months)
    // "soc_anchor_indices": [744, 1416], // Optional (1.5) alternative to the cadence: explicit state indices in 1..T
    "soc_anchor_target": 0.5,           // Target SOC at anchor points (0-1 of installed capacity), default 0.5

    // Optional: yearly capacity degradation (investment clients; see below)
    "degradation_yearly": [5, 3, 2]     // Percent lost per model year, one entry per year
  },

  "schedule": {
    "can_run": null,           // Batteries typically always available
    "must_run": null
  },

  "ancillary_services": {
    "afrr_plus": {
      "can_provide": [1, 1, 1, 1, 1, 1],
      "expected_activation_profit": [80.0, 85.0, 88.0, 90.0, 87.0, 82.0]  // 6 values (4-hour blocks)
    },
    "afrr_minus": {
      "can_provide": [1, 1, 1, 1, 1, 1],
      "expected_activation_profit": [75.0, 80.0, 83.0, 85.0, 82.0, 78.0]  // 6 values (4-hour blocks)
    }
  }
}
```

**Hosted service:** omit `ancillary_services` (operational only; a non-null value is rejected with HTTP 422) and see 2.2.1 for `schedule`. Battery properties left out of the JSON take server defaults (for example `capacity` 10 MWh, `max_power` 5 MW, `efficiency` 0.9); misspelled property names are ignored without an error, so state every rating explicitly.

**SOC Anchoring (Investment Clients):**

SOC anchors force the stored energy to an exact target at chosen points of the horizon. They are model constraints: they can shorten solve times on long horizons, and they can also change the optimum, because the battery may not carry energy across an anchor.

- `soc_anchor_interval_hours`: Interval in hours between anchor points (e.g., 4320 = 6 months, 8760 = 1 year)
- `soc_anchor_indices` (1.5): explicit anchor points as a strictly increasing array of integer state indices in `1..T` for a horizon of `T` intervals. Index `k` is the state after interval `k`; include `T` to anchor the terminal state. Cannot be combined with `soc_anchor_interval_hours`.
- `soc_anchor_target`: target at each anchor point as a fraction in [0, 1] of the installed energy capacity (the optimizer-built capacity when `capacity_sizing` sizes it). Defaults to 0.5 (since 1.5; the 1.4 documentation said it defaulted to `initial_soc`).

All anchor fields are optional. They apply to `battery` and `heat_accumulator` devices.

**SOC Boundary Policy (1.5):** independently of these fields, the request-level `optimization_config.soc_boundary_policy` (3.2.1) defaults to `monthly_fixed`, which adds anchors at every calendar-month end of the planning timezone and at the end of the horizon, with the stored energy fixed at 0.5 of installed capacity. Under `monthly_fixed` a storage device's `soc_anchor_target` must be 0.5 (the default); a job with any other target fails with `TRANSLATION_ERROR`. Send `soc_boundary_policy: "preserve"` to keep only the anchors you specify, for example to use another target or to let the battery carry energy across month ends.

**Opening Stock (1.5):** `initial_soc` is the stored energy at the start of the horizon as a fraction of the energy capacity. It defaults to 0.5 for a fixed capacity and to 0 for an optimizer-sized capacity (`capacity_sizing` without a fixed `reserved`). A positive `initial_soc` with an optimizer-sized capacity is rejected unless the request sets `initial_soc_basis: "built_capacity"`, which makes `initial_soc` a fraction of the capacity the optimizer builds (not of the sizing ceiling). Setting the basis alone does not change the default `initial_soc` of 0. `initial_soc_basis` is also accepted on heat accumulators.

**Yearly Degradation (Investment Clients):**

`degradation_yearly` models battery aging as a yearly capacity-loss curve in percent, one entry per model year: `[5, 3, 2]` = 5% in year 1, 3% in year 2, 2% in year 3. The curve must cover every model year the horizon spans (model years are fixed 8760-hour blocks; a partial final year counts). A longer curve is allowed and the extra entries are ignored, so a full-lifetime curve can serve shorter runs; a shorter curve is rejected with a validation error naming the required count.

The server expands the curve into a stepwise per-interval ceiling on the usable stored energy: `prod(1 - d/100)` times the energy the battery actually has -- the fixed `reserved` energy when `capacity_sizing` is present, otherwise `capacity`. Each year's loss applies from the START of the year it occurs (conservative: year 1 already runs at 95% in the example; prepend `0` for an undegraded first year). Power ratings are unaffected.

Constraints: `initial_soc` must not exceed the year-1 factor (an omitted `initial_soc` adapts to `min(0.5, year-1 factor)` automatically; an explicit conflict is rejected). Not combinable with an optimizer-sized `capacity_sizing` (a fixed `reserved` capacity composes fine). Since 1.5, SOC anchors may be combined with a degradation curve, but anchor targets -- including the 0.5 month-end anchors of the default `monthly_fixed` policy -- are fractions of the undegraded installed capacity and must stay at or below the degraded ceiling, otherwise the model is infeasible. With a curve that falls below 50% of capacity, use `soc_boundary_policy: "preserve"`. A curve that is too short or out of range, an `initial_soc` above the year-1 factor, or a curve combined with an optimizer-sized `capacity_sizing` makes the job fail with `TRANSLATION_ERROR` (it is not rejected at submission).

**Capacity Sizing (Investment Clients):**

Battery properties optionally accept two sizing declarations that turn fixed ratings into optimizer decisions (see section 2.3.11 for the `CapacityReservation` object):

```json
{
  "properties": {
    "capacity": 8.0,           // Sizing ceiling (MWh) when capacity_sizing is set
    "max_power": 10.0,         // Sizing ceiling (MW) when power_sizing is set
    "efficiency": 0.92,

    // Optional: optimizer sizes installed power (MW) in [0, max_power]
    "power_sizing": {
      "periods": "horizon",
      "tariffs": [
        {"name": "string-inverter", "reserved_price": 95000.0, "peak_price": 0.0},
        {"name": "central-inverter", "reserved_price": 70000.0, "peak_price": 0.0, "fixed_price": 40000.0}
      ]
    },

    // Optional: optimizer sizes energy capacity (MWh) in [0, capacity].
    // Full reservation form accepted (menus, bounds, periodic billing);
    // periods "horizon" with reserved_price tiers (EUR/MWh) is the
    // one-shot CAPEX case.
    "capacity_sizing": {
      "periods": "horizon",
      "tariffs": [{"name": "capex", "reserved_price": 30000.0, "peak_price": 0.0}]
    }
  }
}
```

- `power_sizing`: the sized installed power caps both charge and discharge. With `periods: "horizon"` the tariff menu acts as one-shot investment cost tiers (EUR/MW); the cheapest tier applies.
- `capacity_sizing`: sizes the energy capacity with the same tariff semantics (EUR/MWh). An optimizer-sized capacity starts empty by default: `initial_soc` defaults to 0 for sizing runs, and a positive `initial_soc` requires either a fixed `reserved` capacity or `initial_soc_basis: "built_capacity"` (see Opening Stock above). Since 1.5, SOC anchors (explicit, cadence, or the default `monthly_fixed` month-end anchors) are supported with an optimizer-sized capacity; their targets are fractions of the capacity actually built.
- Sizing results are reported per device in `capacity_reservations` (section 2.7).

#### 2.3.2 CHP (Combined Heat and Power)

```json
{
  "name": "CHP1",
  "type": "chp",

  "properties": {
    "gas_input": 8.0,      // Gas consumption at full load (MW)
    "el_output": 3.0,      // Electricity generation at full load (MW)
    "heat_output": 4.0,    // Heat generation at full load (MW)
    "is_binary": true,     // True=on/off only, False=modulating
    "min_power": 0.5       // (optional) if power modulation is limited to e.g. 50%-100% (0-1); not applied by the hosted service
  },

  "schedule": {
    "min_continuous_run_hours": 2.0,
    "max_hours_per_day": 18.0,
    "max_starts_per_day": 3,
    "can_run": [0, 0, 0, 0, 0, 0, 1, 1, 1, ...],  // Can only run 6:00-22:00
    "must_run": null
  },

  "ancillary_services": {
    "afrr_plus": {
      "can_provide": [0, 0, 1, 1, 1, 0],  // Can provide during daytime blocks
      "expected_activation_profit": [0, 0, 52.0, 55.0, 53.0, 0]  // 6 values (4-hour blocks)
    },
    "mfrr_plus": {
      "can_provide": [0, 0, 1, 1, 1, 0],
      "expected_activation_profit": [0, 0, 58.0, 62.0, 60.0, 0]  // 6 values (4-hour blocks)
    }
  }
}
```

#### 2.3.3 Heat Accumulator

```json
{
  "name": "HeatAccumulator1",
  "type": "heat_accumulator",

  "properties": {
    "capacity": 5.0,           // Thermal energy capacity (MWh)
    "max_power": 2.0,          // Charge/discharge power (MW)
    "efficiency": 0.98,        // Storage efficiency (0-1)
    "initial_soc": 0.6,        // Initial state of charge (0-1)
    "loss_rate": 0.001         // Standing losses (fraction/hour, e.g. 0.001 = 0.1%/hour)
  }
}
```

Heat accumulators accept the same optional SOC controls as batteries (`initial_soc_basis`, `soc_anchor_interval_hours`, `soc_anchor_indices`, `soc_anchor_target`) and are subject to the request-level `soc_boundary_policy` (default `monthly_fixed`, see 2.3.1 and 3.2.1).

#### 2.3.4 Photovoltaic

```json
{
  "name": "PV1",
  "type": "photovoltaic",

  "properties": {
    "peak_power_mw": 5.0,
    "location": {
      "latitude": 50.0751,
      "longitude": 14.4378
    },
    "tilt": 35,                // Panel tilt angle (degrees)
    "azimuth": 180,            // Azimuth angle (degrees, 180=south)
    "generation_profile": [0, 0, 0, 0, 0.1, 0.3, ...] // Optional: normalized profile (96 values)
  },

  "schedule": {
    "can_run": [0, 0, 0, 0, 0, 0.2, 0.5, 0.8, ...],  // Generation availability (can be fractional)
    "must_run": null
  },

  "ancillary_services": null
}
```

**Note:** For PV, `can_run` can contain fractional values (0.0 to 1.0) representing normalized generation capability.

#### 2.3.5 Heat Demand

```json
{
  "name": "HeatDemand1",
  "type": "heat_demand",

  "properties": {
    "min_demand_profile": [2.0, 1.8, 1.5, 1.2, ...],  // MW thermal (not MWh!), 96 values
    "max_demand_profile": [2.0, 1.8, 1.5, 1.2, ...]  // MW thermal (not MWh!), 96 values
  },
}
```

#### 2.3.6 Electricity Demand

```json
{
  "name": "ElectricityDemand1",
  "type": "electricity_demand",

  "properties": {
    "max_demand_profile": [3.0, 2.8, 2.5, ...],  // MW electric (not MWh!), 96 or 24 values
    "min_demand_profile": [3.0, 2.8, 2.5, ...]   // MW electric (not MWh!), 96 or 24 values
  }
}
```

#### 2.3.7 Electricity Import (Market Interface)

```json
{
  "name": "ElectricityImport",
  "type": "electricity_import",

  "properties": {
    "price": [30.0, 28.0, 26.0, ...],      // EUR/MWh, 96 or 24 values
    "max_import": 8.0,                      // Maximum import capacity (MW)

    // Optional: per-period capacity limit and charge (section 2.3.11)
    "capacity_reservation": {
      "periods": "calendar_month",
      "tariffs": [
        {"name": "T1", "reserved_price": 86000.0, "peak_price": 30000.0},
        {"name": "T2", "reserved_price": 65000.0, "peak_price": 95000.0}
      ],
      "reserved": 5.0,                      // Contracted capacity (MW); null = optimizer sizes it
      "timezone": "Europe/Prague"
    }
  }
}
```

**Note:** Electricity import devices represent the grid connection for buying electricity. The `price` array represents day-ahead spot prices. The optional `capacity_reservation` models grid capacity tariffs (e.g. the Czech VVN/VN distribution tariff structure effective 2027, with automatic monthly assignment of the cheaper of two tariffs).

#### 2.3.8 Electricity Export (Market Interface)

```json
{
  "name": "ElectricityExport",
  "type": "electricity_export",

  "properties": {
    "price": [30.0, 28.0, 26.0, ...],      // EUR/MWh, 96 or 24 values
    "max_export": 5.0,                      // Maximum export capacity (MW)
    "capacity_reservation": null,           // Optional: same structure as on electricity_import
    "exclusive_with": "ElectricityImport"   // Optional: name of the electricity_import sharing the connection point
  }
}
```

**Note:** Electricity export devices represent the grid connection for selling electricity back to the grid.

**`exclusive_with` (net-metered connection, "import with overflow").** Names the `electricity_import` device in the same site that shares this export's physical connection point. Declares that the two legs never flow in the same interval -- the meter is either importing or exporting. Without it the two legs are independent: whenever the export price is above the import price the optimizer sells the site's generation at the export price and buys the site's load at the import price in the same interval, which no net-metered connection settles. That overstates revenue by at least `min(generation, load) * (export_price - import_price)` per such interval, and by more when the ratings leave room to pass grid power straight through. A cap on the export volume does not fix this; the pairing does.

Semantics and rules:

- In every interval the pair either imports or exports, never both. The surplus is paid at the export price and the deficit is bought at the import price. At intervals with exactly equal prices the reported gross import and export may contain an offsetting pair; the net flow and the objective are unaffected.
- A pair whose export price never exceeds its import price adds no solve cost. Solve time grows with the number of intervals where the export price is higher, and with ratings above the real connection capacity.
- Accepted only on `electricity_export`; the target must be an `electricity_import` in the same site; at most one export may pair with a given import.
- Both devices must carry an explicit rating (`max_export` on the export, `max_import` on the import) equal to the real connection capacity, not a placeholder.
- Violations are rejected at submission with HTTP 422 (request validation error) whose message names the offending device.
- Minimal example: PV 1.0 MW, load 0.6 MW, import 90 EUR/MWh, export 120 EUR/MWh in one hour, both ratings 1.0 MW. Without the pairing the optimizer reports 66 EUR (export 1.0 MWh, import 0.6 MWh), more with larger ratings; with it, 48 EUR (net export 0.4 MWh), which is what the meter pays.
- Requires server 1.5.0 or newer; older servers ignore the field and treat the two legs as independent.
- **Under `strategy: "decomposed"` (server 1.5.4+).** A pair whose export price is above its import price in some intervals is supported by decomposed solves (and therefore by `auto` when it selects decomposition). Every returned schedule respects the one-direction rule in every interval. Such a solve may stop before it can certify the requested tolerance. If it already has a complete schedule, the job completes with `termination_reason: "integer_recourse_stalled"`, `solver_status: "Feasible"` and `is_optimal: false` (3.2.1): the schedule is usable, and `objective_lower_bound` / `objective_upper_bound` show how far from optimal it can be. If it stops before any complete schedule exists, the job fails with `error_code: "OPTIMIZATION_FAILED"`; resubmit with `strategy: "monolithic"`. `integer_recourse_stalled` occurs only in decomposed solves. The direction rule is always enforced; there is no request option that relaxes it.

```json
{
  "name": "GridExport",
  "type": "electricity_export",
  "properties": {
    "price": [120.0, 95.0, ...],
    "max_export": 2.0,
    "exclusive_with": "GridImport"
  }
}
```

#### 2.3.9 Gas Import (Market Interface)

```json
{
  "name": "GasImport",
  "type": "gas_import",

  "properties": {
    "price": [25.0, 25.0, 25.0, ...],      // EUR/MWh, 96 or 24 values
    "max_import": 10.0                      // Maximum import capacity (MW)
  }
}
```

**Note:** Gas import devices represent the gas supply connection. Gas is typically only imported (consumed), not exported. Capacity reservations are not supported on gas import.

#### 2.3.10 Heat Export (Market Interface)

```json
{
  "name": "HeatExport",
  "type": "heat_export",

  "properties": {
    "price": [40.0, 40.0, 40.0, ...],      // EUR/MWh, 96 or 24 values
    "max_export": 3.0                       // Maximum export capacity (MW)
  }
}
```

**Note:** Heat export devices represent connections to district heating networks where excess heat can be sold. Capacity reservations are not supported on heat export.

#### 2.3.11 Capacity Reservations

A `CapacityReservation` object declares a reserved-capacity limit and charge on a device flow. It appears as `capacity_reservation` on electricity market devices and as `power_sizing` / `capacity_sizing` on batteries.

```json
{
  "periods": "calendar_month",   // "calendar_month" | "calendar_year" | "horizon"
  "tariffs": [                   // Price menu; [] declares an unpriced pure limit
    {
      "name": "T1",              // Tariff label, reported back in results
      "reserved_price": 86000.0, // Price per MW of reserved capacity R, per billing period
      "peak_price": 30000.0,     // Price per MW of the period's measured peak
      "fixed_price": 0.0         // Optional fixed charge per period when this tariff applies
    }
  ],
  "reserved": 5.0,               // Contracted capacity; null lets the optimizer size R
  "min_reserved": 0.0,           // Lower bound for an optimized R
  "max_reserved": null,          // Upper bound for R; null derives from the device's maximum flow
  "timezone": "Europe/Prague"    // Optional IANA billing timezone; omit to bill in the planning timezone
}
```

Semantics:

- The watched flow can never exceed the reserved capacity `R`.
- Per billing period, the charge is `fixed_price + reserved_price * R + peak_price * peak`; with several tariffs the cheapest one applies automatically each period.
- Every billing period intersecting the optimization horizon is billed in full (no proration at the horizon edges) -- mind short horizons with `calendar_month` periods.
- Optimizing `R` (`reserved: null`) requires a non-empty tariff menu in which every tariff carries a positive `reserved_price`; an empty `tariffs` list is valid only together with a fixed `reserved` value (unpriced hard limit).
- Billing calendar (server 1.5.3+): with an explicit `timespan.timezone` (2.1.1), `calendar_month` / `calendar_year` periods follow the planning timezone unless the reservation sets its own `timezone`, which is accepted only when it yields the same period boundaries over the horizon (HTTP 400 otherwise).
- Validation errors return HTTP 400 with the device name.

### 2.4 Site Definition

Complete site specification with all devices including market interfaces:

```json
{
  "site_id": "industrial_site_1",
  "description": "Industrial facility with CHP, battery, and solar",

  "devices": [
    {/* Physical devices */},
    {/* Battery device */},
    {/* CHP device */},
    {/* Heat accumulator */},
    {/* PV device */},
    {/* Heat demand */},
    {/* Electricity demand */},

    {/* Market interface devices (grid/network connections) */},
    {/* Electricity import device - represents grid import capacity and pricing */},
    {/* Electricity export device - represents grid export capacity and pricing */},
    {/* Gas import device - represents gas supply connection */}
  ]
}
```

**Note:** Grid connections are represented as market interface devices in the `devices` array. This provides more flexibility as each connection can have its own pricing, capacity limits, and optimization parameters.

**Example with specific devices:**

```json
{
  "site_id": "industrial_site_1",
  "devices": [
    {
      "name": "Battery1",
      "type": "battery",
      "properties": {
        "capacity": 10.0,
        "max_power": 5.0,
        "efficiency": 0.90,
        "initial_soc": 0.5
      }
    },
    {
      "name": "GridImport",
      "type": "electricity_import",
      "properties": {
        "price": [30.0, 28.0, ...],  // 96 or 24 values
        "max_import": 8.0
      }
    },
    {
      "name": "GridExport",
      "type": "electricity_export",
      "properties": {
        "price": [30.0, 28.0, ...],  // 96 or 24 values
        "max_export": 5.0
      }
    },
    {
      "name": "GasSupply",
      "type": "gas_import",
      "properties": {
        "price": [25.0, 25.0, ...],  // 96 or 24 values
        "max_import": 10.0
      }
    }
  ]
}
```

### 2.5 Market Forecasts

#### 2.5.1 Day-Ahead Market Prices

**Note:** Day-ahead electricity and gas prices are now specified directly in the market interface device properties (see sections 2.3.7-2.3.10). Each market device has its own `price` array with 96 or 24 values.

**Example:**
```json
{
  "devices": [
    {
      "name": "GridImport",
      "type": "electricity_import",
      "properties": {
        "price": [30.0, 32.5, 28.0, ...],  // EUR/MWh, 96 or 24 values
        "max_import": 8.0
      }
    }
  ]
}
```

#### 2.5.2 Ancillary Services Forecast

```json
{
  "ancillary_services": {
    "afrr_plus": {  // must be included if ancillary services are selected at any device level
      "max_accepted_price_forecast": [15.0, 18.0, 17.0, 19.0, 18.5, 16.0],  // Expected auction price
      "period_duration_hours": 4
    },
    "afrr_minus": {
      "max_accepted_price_forecast": [12.0, 14.0, 13.5, 15.0, 14.0, 13.0],
      "period_duration_hours": 4
    },
    "mfrr_plus": {
      "max_accepted_price_forecast": [20.0, 23.0, 22.0, 24.0, 23.5, 21.0],
      "period_duration_hours": 4
    },
    "mfrr_minus": {
      "max_accepted_price_forecast": [18.0, 20.0, 19.5, 21.0, 20.5, 19.0],
      "period_duration_hours": 4
    }
  }
}
```

#### 2.5.3 Opportunity Costs

Opportunity costs can be specified in multiple ways:

**Option 1: Global constant**
```json
{
  "opportunity_costs": {
    "global": 5.0  // EUR/MWh for all times and devices
  }
}
```

**Option 2: Time-varying (standard intervals)**
```json
{
  "opportunity_costs": {
    "by_interval": [3.0, 4.0, 5.0, 6.0, ...]  // EUR/MWh, 96 values (15-min) (or 24 values in 1-regime)
  }
}
```

**Option 3: Device-specific with intervals**
```json
{
  "opportunity_costs": {
    "by_device": {
      "Battery1": [3.0, 4.0, 5.0, 6.0, ...],  // EUR/MWh, 96 values (15-min) (or 24 values in 1-regime)
      "CHP1": [3.0, 4.0, 5.0, 6.0, ...]      // EUR/MWh, 96 values (15-min) (or 24 values in 1-regime)
    }
  }
}
```

### 2.6 Output: Bid Curves

#### 2.6.1 Day-Ahead Bids

```json
{
  "da_bids": [
    {
      "period_start": "2025-11-06T00:00:00+01:00",
      "period_end": "2025-11-06T00:15:00+01:00",
      "bids": [
        {"price": 25.0, "quantity_mw": 2.0},   // Willing to export 2 MW at 25 EUR/MWh
        {"price": 30.0, "quantity_mw": 4.0},   // Or export 4 MW at 30 EUR/MWh
        {"price": 35.0, "quantity_mw": 5.0}    // Or export 5 MW at 35 EUR/MWh
      ]
    },
    {
      "period_start": "2025-11-06T00:15:00+01:00",
      "period_end": "2025-11-06T00:30:00+01:00",
      "bids": [
        {"price": 28.0, "quantity_mw": -3.0},  // Negative = import (buy 3 MW at 28 EUR/MWh)
        {"price": 26.0, "quantity_mw": -5.0}   // Or buy 5 MW at 26 EUR/MWh
      ]
    }
    // ... 96 periods total (15-min resolution) or 24 periods (1-hour resolution)
  ]
}
```

**Note:** Positive quantity = export (sell), negative quantity = import (buy)

#### 2.6.2 Ancillary Services Bids

```json
{
  "ancillary_bids": {
    "afrr_plus": [
      {
        "period_start": "2025-11-06T00:00:00+01:00",
        "period_end": "2025-11-06T04:00:00+01:00",
        "bids": [
          {"price": 15.0, "capacity_mw": 2.0},   // Offer 2 MW reserve at 15 EUR/MW
          {"price": 18.0, "capacity_mw": 3.0},   // Or 3 MW at 18 EUR/MW
          {"price": 22.0, "capacity_mw": 4.0}    // Or 4 MW at 22 EUR/MW
        ]
      },
      {
        "period_start": "2025-11-06T04:00:00+01:00",
        "period_end": "2025-11-06T08:00:00+01:00",
        "bids": [
          {"price": 16.0, "capacity_mw": 2.0},
          {"price": 19.0, "capacity_mw": 3.5},
          {"price": 23.0, "capacity_mw": 4.5}
        ]
      }
      // ... 6 periods total (4-hour blocks)
    ],
    "afrr_minus": [
      // Same structure
    ],
    "mfrr_plus": [
      // Same structure
    ],
    "mfrr_minus": [
      // Same structure
    ]
  }
}
```

### 2.7 Output: Device Schedules

Device schedules are organized by site. The original contract reports each site separately under its site_id key, as below; the hosted service merges all submitted sites into one and reports it under the first site_id (see the result notes after the example).

```json
{
  "sites": {
    "industrial_site_1": {
      "device_schedules": {
        "Battery1": {
          "flows": {
            "electricity": [2.0, -3.5, 0.0, ...],  // MW (not MWh!), 96 or 24 values (positive=discharge, negative=charge)
          },
          "soc": [5.0, 4.8, 5.1, ...],             // Stored energy (MWh) at the START of each interval, one value
                                                   // per interval; the end-of-horizon state is not included
          "ancillary_reservations": {
            "afrr_plus": [0, 0, 2.0, 2.0, ...],    // Reserved capacity (MW), 96 or 24 values
            "afrr_minus": [1.5, 1.5, 0, 0, ...]
          }
        },
        "CHP1": {
          "flows": {
            "gas": [-8.0, -8.0, 0.0, ...],         // MW (not MWh!), negative = consumption, 96 or 24 values
            "electricity": [3.0, 3.0, 0.0, ...],   // MW (not MWh!), positive = generation, 96 or 24 values
            "heat": [4.0, 4.0, 0.0, ...],          // MW (not MWh!), 96 or 24 values
          },
          "binary_status": [1, 1, 0, ...],         // 96 or 24 values
          "ancillary_reservations": {
            "mfrr_plus": [0, 0, 1.5, 1.5, ...]     // MW, 96 or 24 values
          }
        },
        "ElectricityImport": {
          "flows": {
            "electricity": [0.0, 3.5, 2.0, ...]
          },
          // Present when the device carries a capacity reservation or sizing
          "capacity_reservations": [
            {
              "kind": "capacity_reservation",      // "power_sizing" | "capacity_sizing" | "capacity_reservation"
              "material": "electricity",
              "meter": "electricity_output_flow",  // Metered quantity: port flow name for market devices,
                                                   // "electricity_power" / "electricity_capacity" for a
                                                   // battery's power / energy sizing (disambiguates the two)
              "reserved": 5.0,                     // Contracted or optimizer-sized capacity (MW; MWh for capacity_sizing)
              "total_payment": 6672000.0,          // Sum of all period payments (EUR; 12 monthly periods, one shown)
              "periods": [
                {
                  "start": "2027-01-01T00:00:00+01:00",  // ISO 8601, billing timezone
                  "end": "2027-02-01T00:00:00+01:00",
                  "peak": 4.2,                     // Measured peak in the period (MW)
                  "tariff": "T1",                  // Selected tariff (null for unpriced limits)
                  "payment": 556000.0              // 86000*5.0 + 30000*4.2 (T1 reserved + peak charge)
                }
              ]
            }
          ]
        }
        // ... all devices for this site
      },
      "grid_flows": {
        "import": [0, 3.5, 2.0, ...],              // MW imported from grid, 96 or 24 values
        "export": [-2.0, 0, 0, ...]                // MW exported to grid, reported as NEGATIVE values
      }
    },
    "residential_site_1": {
      "device_schedules": {
        // ... devices for second site
      },
      "grid_flows": {
        // ... grid flows for second site
      }
    }
  },

  "summary": {
    "expected_profit": 7200.50,                // EUR, objective value of the returned plan
    "total_da_revenue": null,                  // Present in the hosted response but not filled
    "total_cost": null,                        // Present in the hosted response but not filled
    "solver_status": "Optimal",                // "Optimal" | "Feasible" (see below)
    "solve_time_seconds": 2.5,                 // Solver time
    "sites_count": 1,                          // Number of optimized sites (see note below)

    // Solve certificate: is_optimal, termination_reason, optimality_gap since server 1.5.2;
    // the other fields since its 2026-09-11 release. All nullable; absent on older servers
    "is_optimal": true,                        // Bounds meet an enabled tolerance (3.2.1)
    "termination_reason": "absolute_gap",      // Actual stop reason (see below)
    "optimality_gap": 0.0125,                  // Relative gap to the proven bound (fraction; 0.0 = proven optimum)
    "objective_lower_bound": 7200.50,          // Certified bounds on the optimum of the selected model,
    "objective_upper_bound": 7290.50,          // in objective units (EUR); null when unknown
    "absolute_gap": 90.0,                      // upper - lower; null when either bound is unknown
    "requested_strategy": "auto",              // As requested: "auto" | "monolithic" | "decomposed"
    "used_strategy": "decomposed",             // What actually ran: "monolithic" | "decomposed"
    "fallback_reason": null,                   // Why "auto" fell back to "monolithic", if it did
    "soc_boundary_policy": "monthly_fixed",    // SOC policy of the model the bounds apply to
    "elapsed_time_seconds": 3.1                // Total optimization time incl. model preparation and extraction
  },

  // Planning calendar of the job (server 1.5.3+; absent in results stored by older servers)
  "timespan": {
    "period_start": "2026-12-31T23:00:00+00:00",   // UTC instants
    "period_end": "2027-12-31T23:00:00+00:00",
    "resolution": "1h",
    "timezone": "Europe/Prague",                    // Planning timezone (2.1.1); "UTC" for legacy requests
    "timezone_source": "explicit",                  // "explicit" | "legacy_utc" (request omitted timezone)
    "timezone_rules_sha256": "3f1c...e9"            // Fingerprint of the timezone rules the server used (64 hex chars)
  }
}
```

**Result notes (hosted service):**

- Results are retrieved with `GET /api/v1/jobs/{job_id}/result` and wrapped as `{"job_id", "status": "completed", "objective_value", "result": {...}}`; the object above is the `result` member (3.3).
- The hosted service optimizes all devices of all submitted sites together as one site and reports them under the first site's `site_id`, with `sites_count: 1`. Give devices unique names across sites.
- `solver_status` is `"Optimal"` when valid bounds meet an enabled optimality tolerance and `"Feasible"` when the solve stopped earlier (time limit, iteration limit, interrupt, or a stalled decomposition) with the best plan found so far. Before server 1.5.2 a job that hit the time limit was also reported as optimal.
- `termination_reason` keeps the actual stop reason even when the bounds already meet a tolerance. Values include `optimal`, `absolute_gap`, `relative_gap`, `time_limit`, `iteration_limit`, `interrupt`, `objective_bound`, `objective_target`, `limit` and, for decomposed solves, `integer_recourse_stalled` (2.3.8, 3.2.1).
- `objective_lower_bound` / `objective_upper_bound` include all objective constants and respect the objective sense: when maximizing profit the returned plan supplies the lower bound. The bounds certify the model that was solved, including its `soc_boundary_policy`; bounds of a `monthly_fixed` run say nothing about the `preserve` model.
- `elapsed_time_seconds` covers model preparation, solving and result extraction; `solve_time_seconds` is solver time only. For a result recovered from a checkpoint after a timeout (3.2), `elapsed_time_seconds` is measured when that checkpoint was captured.
- The `timespan` object carries the planning calendar of 2.1.1. `period_start` / `period_end` are UTC instants; `timezone_rules_sha256` identifies the exact rules used, for reproducibility.

### 2.8 Locked Reservations (Use Case 2)

For device planning with pre-committed ancillary services:

```json
{
  "locked_reservations": {
    "afrr_plus": {
      "capacity": [0, 0, 3.0, 2.5, 0, 0],  // MW for each 4-hour block (00-04, 04-08, 08-12, 12-16, 16-20, 20-24)
      "devices": ["Battery1", "CHP1"]       // Devices providing this reservation
    },
    "afrr_minus": {
      "capacity": [0, 0, 0, 0, 0, 0],
      "devices": []
    },
    "mfrr_plus": {
      "capacity": [0, 0, 0, 0, 2.0, 0],     // 2 MW reserved in block 4 (16:00-20:00)
      "devices": ["CHP1"]
    },
    "mfrr_minus": {
      "capacity": [0, 0, 0, 0, 0, 0],
      "devices": []
    }
  }
}
```

**Notes:**
- `capacity`: Array of 6 values (MW) for 4-hour blocks aligned with ancillary service periods
- `devices`: List of device names that must provide this reserved capacity
- Blocks: [00-04, 04-08, 08-12, 12-16, 16-20, 20-24]

## 3. API Endpoints

### 3.1 Use Case 1: Optimal Bidding

> **Not served by the hosted service since the 2026-09-11 release of server 1.5.2** (see the scope note at the top). Kept as reference for the operational contract.

Generate optimal bid curves for DA market and ancillary services.

**Client Type:** ⚠️ **Operational Only**

**Endpoint:** `POST /api/v1/jobs/optimal-bidding`

**Access Control:**
- ✅ Operational clients (`op_*`): Full access
- ❌ Investment clients (`inv_*`): 403 Forbidden

**Request Body:**

```json
{
  "sites": [
    {
      /* Site definition (see 2.4) */
    },
    {
      /* Additional sites (optional) */
    }
  ],
  "timespan": {
    "period_start": "2025-11-06T00:00:00+01:00",
    "period_end": "2025-11-07T00:00:00+01:00",
    "resolution": "15min"
  },
  "market_forecasts": {
    "da_price_forecast": [30.0, 32.5, ...],
    "ancillary_services": {
      /* Ancillary services forecast (see 2.5.2) */
    }
  },
  "opportunity_costs": {
    /* Opportunity costs (see 2.5.3) */
  },
  "optimization_config": {
    "max_bid_steps": 10,                   // Maximum steps in bid curves
    "objective": "expected_profit",        // Optimization objective
    "time_limit_seconds": 300              // Solver timeout
  }
}
```

**Response (202 Accepted):**

```json
{
  "job_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "pending",
  "created_at": "2025-11-06T10:30:00+01:00",
  "message": "Optimization job created successfully"
}
```

### 3.2 Use Case 2: Device Planning

Create an operating schedule (and, for investment planning, sizing decisions) for the site devices over the requested horizon.

**Client Type:** ✅ **Investment** on the hosted service (operational access is reference material only, see the scope note at the top)

**Endpoint:** `POST /api/v1/jobs/device-planning`

**Access Control:**
- ✅ Investment clients (`inv_*`): Max 100,000 intervals, NO ANS features
- Operational clients (`op_*`): not accepted by the hosted service since the 2026-09-11 release of server 1.5.2 (HTTP 401); the operational column below is reference material

**Validation Rules by Client Type:**

| Field | Operational | Investment |
|-------|-------------|------------|
| `timespan.resolution` | "15min" or "1h" | "1h" only |
| `timespan` interval count | ≤ 296 | ≤ 100,000 |
| `timespan.timezone` | - | IANA planning timezone; omission deprecated (see 2.1.1) |
| `devices[].ancillary_services` | Allowed | **Forbidden** (must be null/omitted) |
| `devices[].schedule` | Allowed | Accepted (array lengths checked) but **not applied**, see 2.2.1 |
| `locked_reservations`, `market_forecasts`, `opportunity_costs` | Allowed | **Forbidden** (must be null/omitted) |
| `devices[].properties.capacity_reservation` / `power_sizing` / `capacity_sizing` | **Forbidden** (403) | Allowed (see 2.3.11) |
| `investment_parameters` | Accepted (adds `investment_metrics` to the result) | Recommended (`discount_rate`, `project_lifetime_years`) |
| `optimization_config.time_limit_seconds` | ≤ 300 | ≤ 3600 |
| `optimization_config.mip_gap` | - | Optional; any finite value ≥ 0 (see 3.2.1) |
| `optimization_config.abs_gap` | - | Optional; any finite value ≥ 0, in EUR (see 3.2.1) |
| `optimization_config.strategy` | - | `"auto"` (default), `"monolithic"`, `"decomposed"` (see 3.2.1) |
| `optimization_config.soc_boundary_policy` | - | `"monthly_fixed"` (default), `"preserve"` (see 3.2.1) |

**Investment parameters:** `investment_parameters` carries the global financial inputs only: `discount_rate` (0-0.5) and `project_lifetime_years` (1-50), both required when the object is present. When provided, the response includes `investment_metrics` with `annual_revenue_by_year` / `annual_costs_by_year`; the annual costs include all capacity-reservation charges (attributed to the year containing each billing period's start). NPV/IRR are computed client-side.

**Time limit and timeout (hosted service, since the 2026-09-11 release of server 1.5.2):**
- `time_limit_seconds` is the job's budget once it starts running; request preparation counts against it, queue waiting does not. When it is omitted the server applies its configured default (900 seconds in the standard configuration). Requests above the maximum (3600 seconds in the standard configuration) are rejected with HTTP 400.
- When the solver reaches the budget it stops and returns the best plan found so far: the job completes with `termination_reason: "time_limit"` (2.7). `solver_status` is `"Feasible"` and `is_optimal` is `false` unless the bounds already meet an enabled tolerance. If no plan exists at that point, the job fails with `error_code: "SOLVER_TIMEOUT"`. A tolerance (3.2.1) does not guarantee that the solve finishes before the budget runs out.
- If the job is still running after its budget plus a processing allowance, it is stopped. If the server captured a complete intermediate plan during the solve, the job completes with that plan (its `elapsed_time_seconds` is the capture time); otherwise the job fails with `error_code: "SOLVER_TIMEOUT"`. Intermediate plans are not available for every model or strategy.
- The hosted service runs one optimization at a time, in submission order across all users (first in, first out). A `pending` job waits for the jobs submitted before it.

**Request Body (investment):**

```json
{
  "sites": [
    {
      /* Site definition (see 2.4); market devices carry their own price arrays */
    }
  ],
  "timespan": {
    "period_start": "2027-01-01T00:00:00+01:00",
    "period_end": "2028-01-01T00:00:00+01:00",
    "resolution": "1h",
    "timezone": "Europe/Prague"            // IANA planning timezone (2.1.1)
  },
  "optimization_config": {
    "time_limit_seconds": 1800,            // <= 3600
    "strategy": "auto",                    // "auto" | "monolithic" | "decomposed" (3.2.1)
    "abs_gap": 100.0,                      // Absolute tolerance in EUR (3.2.1)
    "mip_gap": null,                       // Relative tolerance as a fraction; null = none
    "soc_boundary_policy": "monthly_fixed" // "monthly_fixed" | "preserve" (3.2.1)
  },
  "investment_parameters": {
    "discount_rate": 0.08,
    "project_lifetime_years": 15
  }
}
```

**Response (202 Accepted):**

```json
{
  "job_id": "660e8400-e29b-41d4-a716-446655440001",
  "status": "pending",
  "message": "Job accepted and queued for processing",
  "estimated_completion_seconds": 174      // Rough estimate, capped at the time limit
}
```

When `timespan.timezone` is omitted, `message` also carries the deprecation notice of 2.1.1.

**Duplicate submissions.** A request identical to one the same user submitted in the last 24 hours that is still `pending`, `running` or `completed` is not queued again: the 202 response returns the existing `job_id` and its current `status`, with the same "accepted" message. Change the request (for example its `metadata`) to force a new job.

#### 3.2.1 Optimization Configuration (Investment, API 1.5)

The `optimization_config` object controls how the job is solved. All fields are optional.

| Field | Accepted values | Default when omitted or `null` |
|-------|-----------------|--------------------------------|
| `time_limit_seconds` | Integer ≥ 1, up to the server maximum (3600 in the standard configuration) | Server default (900 in the standard configuration) |
| `strategy` | `"auto"`, `"monolithic"`, `"decomposed"` | `"auto"` |
| `mip_gap` | Finite number ≥ 0; a fraction (`0.01` = 1%) | No relative criterion |
| `abs_gap` | Finite number ≥ 0, in objective units (EUR) | `1000` if `mip_gap` is also omitted/null; otherwise no absolute criterion |
| `soc_boundary_policy` | `"monthly_fixed"`, `"preserve"` | `"monthly_fixed"` |

Negative, infinite, NaN or boolean gap values, and unknown `strategy` / `soc_boundary_policy` values, are rejected at submission with HTTP 422.

**Optimality tolerances (`mip_gap`, `abs_gap`).** The tolerances decide when the solver may stop and report a certified result:

| Tolerances supplied | Stopping criteria in effect |
|---------------------|-----------------------------|
| Neither (or both `null`) | Absolute gap of 1000 EUR |
| Only `abs_gap` | That absolute gap; no relative criterion |
| Only `mip_gap` | That relative gap; no absolute criterion |
| Both | Either criterion is enough to certify the result |

An explicit `0` is kept as given (prove the optimum exactly, subject to the time limit). `mip_gap` has no upper bound since server 1.5.1; earlier servers rejected values above 0.1, and the 1.4 documentation gave it a default of 0.01, which no longer applies since the 2026-09-11 release of server 1.5.2 -- send `"mip_gap": 0.01` explicitly to request a 1% relative tolerance. A larger gap returns sooner with a looser guarantee.

**Python client default differs from raw HTTP.** The Python investment client 1.5.5 (and its MCP tools) sends `abs_gap: 100` whenever the strategy is `decomposed`, `auto` or omitted and no `abs_gap` is given, even if `mip_gap` is set, and it rejects `abs_gap` below 1 EUR for those strategies before submission. A raw HTTP request that omits both gaps gets the server default of 1000 EUR instead, and the server itself accepts any `abs_gap` ≥ 0 with any strategy. The Python client also sends `time_limit_seconds: 300` unless told otherwise, where a raw request that omits it gets the server default (900 seconds in the standard configuration). Send `abs_gap` and `time_limit_seconds` explicitly if you need the same behaviour from both paths. The Python client omits `mip_gap` unless you set it; its MCP submission tool sends `mip_gap: 0.01` unless told to send `null`.

**Strategy (`strategy`).**
- `monolithic`: solves the whole horizon as one model.
- `decomposed`: a decomposition approach intended for long horizons; it depends on the planning calendar (2.1.1). Not every model can be decomposed. An explicit `decomposed` request for an unsupported model fails with `error_code: "TRANSLATION_ERROR"` and a message naming the reason (for example a capacity-reservation tariff menu billed per `calendar_year`, or a `solver` other than the default `"highs"`).
- `auto` (default): the server chooses. It runs `monolithic` for horizons shorter than 12 calendar months and whenever decomposition is not possible, and reports why in `summary.fallback_reason`.
- The result reports `requested_strategy` and `used_strategy` (2.7). The selected `soc_boundary_policy` applies unchanged on a fallback.
- A decomposed solve can stop when it cannot close the gap any further, for example with `exclusive_with` pairs (2.3.8). With a complete schedule in hand it completes with `termination_reason: "integer_recourse_stalled"`, `solver_status: "Feasible"` and `is_optimal: false`; the schedule satisfies every constraint and the objective bounds show how far from optimal it can be. Without one, the job fails with `error_code: "OPTIMIZATION_FAILED"`; resubmit with `strategy: "monolithic"`. Once a decomposed solve has started, `auto` does not fall back.

**SOC boundary policy (`soc_boundary_policy`).**
- `monthly_fixed` (default): every `battery` and `heat_accumulator` must hold exactly 0.5 of its installed energy capacity at each calendar-month end of the planning timezone (2.1.1; UTC for legacy requests) and at the end of the horizon, including a partial final month. For an optimizer-sized capacity this is half of the capacity actually built. The policy adds these anchors to any the device specifies; it does not change the opening stock (`initial_soc`). It requires `soc_anchor_target` 0.5 on every storage device (the default).
- `preserve`: keeps only the SOC constraints the request specifies (`initial_soc`, anchors, degradation ceiling). Use it to let storage carry energy across month ends or to use another anchor target. To approximate a pre-1.5 run, also send `mip_gap: 0.01` and, where anchors are used, set `soc_anchor_target` explicitly (1.4 defaulted it to `initial_soc`).
- The policy changes the model and therefore can change the plan and the optimum. The result's `soc_boundary_policy` names the model its bounds certify.

**Certificates.** `is_optimal: true` means the reported bounds satisfy at least one enabled tolerance; it does not require `termination_reason` to be `optimal`. Always check `is_optimal` and the bounds rather than the job status: a `completed` job is not by itself an optimal one.

### 3.3 Get Job Status and Results

**Hosted service (server 1.5.3+).** Status and result are two endpoints:

- `GET /api/v1/jobs/{job_id}` returns the job status. Status is one of `pending`, `running`, `completed`, `failed`, `cancelled`. A failed job carries the stored `error_code` and `error_message` (returned through polling since server 1.5.3).
- `GET /api/v1/jobs/{job_id}/result` returns the result of a `completed` job as `{"job_id", "status": "completed", "objective_value", "result"}`, where `result` has the shape of section 2.7 (`sites`, `summary`, `timespan`, and `investment_metrics` when requested). It returns HTTP 409 for a job that is not completed and HTTP 404 for an unknown job or an expired result.

```json
{
  "job_id": "660e8400-e29b-41d4-a716-446655440001",
  "status": "failed",
  "created_at": "2026-11-30T10:30:00Z",
  "started_at": "2026-11-30T10:30:05Z",
  "completed_at": "2026-11-30T10:30:23Z",          // Also set when a job fails
  "objective_value": null,
  "solver_time": null,
  "total_time": 18.2,
  "error_code": "TRANSLATION_ERROR",
  "error_message": "Request translation error: ...",
  "suggestion": null
}
```

Failure codes include `TRANSLATION_ERROR` (the request cannot be modelled as sent, for example an unsupported explicit `decomposed` request or a `monthly_fixed` request with an anchor target other than 0.5; not retried), `SOLVER_TIMEOUT` (3.2), `PROBLEM_INFEASIBLE`, `PROBLEM_UNBOUNDED`, `OPTIMIZATION_FAILED` and `INTERNAL_ERROR` (transient failures are retried before the job fails). A job that reaches its time limit with a plan is `completed`, not `failed` (3.2); check `summary.is_optimal`.

The examples below show the original single-endpoint contract and are kept for reference.

**Endpoint:** `GET /api/v1/jobs/{job_id}`

**Response (Job Running - 200 OK):**

```json
{
  "job_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "running",
  "created_at": "2025-11-06T10:30:00+01:00",
  "started_at": "2025-11-06T10:30:05+01:00",
  "progress": 45,  // Percentage (optional)
  "message": "Optimization in progress"
}
```

**Response (Job Completed - 200 OK):**

For Use Case 1:
```json
{
  "job_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "completed",
  "created_at": "2025-11-06T10:30:00+01:00",
  "started_at": "2025-11-06T10:30:05+01:00",
  "completed_at": "2025-11-06T10:30:15+01:00",
  "result": {
    "da_bids": [
      /* DA bid curves (see 2.6.1) */
    ],
    "ancillary_bids": {
      /* Ancillary bid curves (see 2.6.2) */
    },
    "sites": {
      /* Site-organized device schedules (see 2.7) */
    },
    "summary": {
      /* Optimization summary */
    }
  }
}
```

For Use Case 2:
```json
{
  "job_id": "660e8400-e29b-41d4-a716-446655440001",
  "status": "completed",
  "result": {
    "sites": {
      /* Site-organized device schedules and grid flows (see 2.7) */
    },
    "summary": {
      /* Optimization summary */
    },
    "investment_metrics": {
      /* Present when the request carried investment_parameters (see 3.2):
         annual_revenue_by_year, annual_costs_by_year, total_revenue_10y,
         total_costs_10y; npv/irr are computed client-side */
    }
  }
}
```

**Response (Job Failed - 200 OK):**

```json
{
  "job_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "failed",
  "created_at": "2025-11-06T10:30:00+01:00",
  "started_at": "2025-11-06T10:30:05+01:00",
  "failed_at": "2025-11-06T10:30:12+01:00",
  "error": {
    "code": "infeasible",
    "message": "Optimization problem is infeasible. Cannot satisfy all constraints.",
    "details": {
      "conflicting_constraints": [
        "HeatDemand1: must_run requirement conflicts with heat generation capacity",
        "Battery1: SOC constraints violated in periods 45-60"
      ]
    }
  }
}
```

**Response (Job Not Found - 404 Not Found):**

```json
{
  "error": {
    "code": "job_not_found",
    "message": "Job with ID 550e8400-e29b-41d4-a716-446655440000 not found"
  }
}
```

### 3.4 Cancel/Delete Job

**Endpoint:** `DELETE /api/v1/jobs/{job_id}`

**Hosted service:** only `pending` or `running` jobs can be cancelled; the response is the job status object of 3.3 with `status: "cancelled"`. Any other status returns HTTP 409. Cancellation of a running job shows in the API immediately; the optimization itself is stopped in the background.

**Response (200 OK):**

```json
{
  "job_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "cancelled",
  "message": "Job cancelled successfully"
}
```

**Response (Job Already Completed - 409 Conflict):**

```json
{
  "error": {
    "code": "cannot_cancel",
    "message": "Cannot cancel job in status 'completed'"
  }
}
```

### 3.5 Bulk Cancel All Jobs

**Endpoint:** `DELETE /api/v1/jobs`

**Client Type:** ✅ **Investment** (operational keys are not accepted by the hosted service)

**Description:** Cancel all pending or running jobs for the authenticated user in a single request. Useful for cleanup when shutting down applications or when jobs are no longer needed.

**Request Body:** None (authentication via API key header)

**Response (200 OK):**

```json
{
  "cancelled_count": 5,
  "cancelled_jobs": [
    "550e8400-e29b-41d4-a716-446655440000",
    "550e8400-e29b-41d4-a716-446655440001",
    "550e8400-e29b-41d4-a716-446655440002",
    "550e8400-e29b-41d4-a716-446655440003",
    "550e8400-e29b-41d4-a716-446655440004"
  ],
  "message": "Cancelled 5 job(s)"
}
```

**Behavior:**
- Only affects jobs with status `pending` or `running`
- Completed, failed, and already-cancelled jobs are unaffected
- A running optimization is stopped in the background; the job shows `cancelled` immediately
- Returns count and list of cancelled job IDs
- Returns `cancelled_count: 0` and empty list if no jobs to cancel

**Response (401 Unauthorized):**

```json
{
  "error": {
    "code": "unauthorized",
    "message": "Invalid or missing API key"
  }
}
```

### 3.6 Service Health and Capabilities

**Endpoint:** `GET /health` (no API key required)

**Response (200 OK):**

```json
{
  "status": "healthy",
  "version": "1.5.4",                 // Server version
  "api_version": "1.5",               // API MAJOR.MINOR (compare with the client, see VERSIONING.md)
  "features": ["planning_timezone"],  // Capabilities this server implements (server 1.5.3+)
  "environment": "production",
  "timestamp": "2026-11-30T10:30:00.000000"
}
```

`features` lists capabilities that a version number alone does not establish. `planning_timezone` means the server honours `timespan.timezone` and returns result `timespan` metadata (2.1.1); servers without it ignore the field. Clients should check the feature before relying on named-zone calendars; the Python investment client 1.5.5 requires it before submitting (checked once per client instance).

## 4. Error Handling

**Hosted service error shapes.** Requests that fail schema validation (field types and ranges, `timespan` / `timezone` / resolution rules including the 100,000-interval limit, price-array lengths, `exclusive_with` pairing, SOC anchor fields, unknown `strategy` / `soc_boundary_policy` values, gap values) are rejected with **HTTP 422** and a body of the form `{"detail": [{"loc": [...], "msg": "...", "type": "..."}]}`. Checks made after schema validation return **HTTP 400** with `{"detail": "..."}`, for example the time-limit cap, capacity-reservation rules, billing-calendar compatibility, profile and schedule array lengths, and a missing `value_per_mwh`. **HTTP 503** means the server could not load the planning timezone rules; retry later. None of these creates a job. Some input problems are found only when the job runs (for example degradation, opening-stock and SOC-policy conflicts) and fail the job with `TRANSLATION_ERROR`. Problems found once the job runs are reported through job status (`error_code`, `error_message`, section 3.3). The structured `error` objects below describe the original contract.

### 4.1 Validation Errors (400 Bad Request)

```json
{
  "error": {
    "code": "validation_error",
    "message": "Request validation failed",
    "details": [
      {
        "field": "site.devices[0].properties.capacity_mwh",
        "message": "Must be a positive number"
      },
      {
        "field": "timespan.period_start",
        "message": "Must be an ISO 8601 datetime with a UTC offset that matches timespan.timezone (see 2.1.1)"
      },
      {
        "field": "site.devices[0].schedule.can_run",
        "message": "Array length must be 96 (15-min) or 24 (1-hour) matching timespan resolution"
      },
      {
        "field": "site.devices[1].ancillary_services.afrr_plus.expected_activation_profit",
        "message": "Must have 6 values (4-hour blocks)"
      }
    ]
  }
}
```

### 4.2 Optimization Errors

**Infeasible Problem:**
```json
{
  "error": {
    "code": "infeasible",
    "message": "No feasible solution exists for the given constraints",
    "details": {
      "conflicting_constraints": ["..."]
    }
  }
}
```

**Solver Timeout:** on the hosted service a job that reaches its time limit with a plan completes with `solver_status: "Feasible"` (3.2); `SOLVER_TIMEOUT` is reported only when no plan is available. Example of the original contract:
```json
{
  "error": {
    "code": "SOLVER_TIMEOUT",
    "message": "Solver exceeded time limit of 300 seconds",
    "details": {
      "best_solution_gap": 5.2  // Percentage gap from optimal
    }
  }
}
```

**Unbounded Problem:**
```json
{
  "error": {
    "code": "unbounded",
    "message": "Optimization problem is unbounded (objective can increase indefinitely)",
    "details": {}
  }
}
```

### 4.3 Server Errors (500 Internal Server Error)

```json
{
  "error": {
    "code": "internal_error",
    "message": "An unexpected error occurred",
    "request_id": "req_123456789"  // For support/debugging
  }
}
```

### 4.4 Access Control Errors (403 Forbidden)

#### 4.4.1 Wrong Endpoint for Client Type

Investment clients attempting to access optimal bidding:

```json
{
  "error": {
    "code": "forbidden_client_type",
    "message": "Investment clients cannot access optimal-bidding endpoint",
    "allowed_endpoints": ["/api/v1/jobs/device-planning"],
    "client_type": "investment"
  }
}
```

#### 4.4.2 Forbidden Feature Usage

Investment clients using ancillary services:

```json
{
  "error": {
    "code": "forbidden_feature",
    "message": "Ancillary services not available for investment clients",
    "field": "devices[0].ancillary_services",
    "client_type": "investment"
  }
}
```

Investment clients using locked reservations:

```json
{
  "error": {
    "code": "forbidden_feature",
    "message": "Locked reservations not available for investment clients",
    "field": "locked_reservations",
    "client_type": "investment"
  }
}
```

#### 4.4.3 Limit Exceeded

Operational client exceeding interval limit:

```json
{
  "error": {
    "code": "limit_exceeded",
    "message": "Operational clients limited to 296 intervals",
    "requested": 8760,
    "max_allowed": 296,
    "suggestion": "Use investment client (inv_*) for long-term planning horizons"
  }
}
```

Investment client exceeding interval limit:

```json
{
  "error": {
    "code": "limit_exceeded",
    "message": "Investment clients limited to 100,000 intervals",
    "requested": 150000,
    "max_allowed": 100000
  }
}
```

Investment client using 15-minute resolution:

```json
{
  "error": {
    "code": "invalid_resolution",
    "message": "Investment clients only support 1-hour resolution",
    "requested": "15min",
    "allowed": ["1h"],
    "client_type": "investment"
  }
}
```

## 5. Complete Examples

### 5.1 Example: Optimal Bidding Request

```json
{
  "sites": [
    {
      "site_id": "example_site_1",
      "devices": [
      {
        "name": "Battery1",
        "type": "battery",
        "properties": {
          "capacity": 10.0,
          "max_power": 5.0,
          "efficiency": 0.90,
          "initial_soc": 0.5
        },
        "schedule": null,
        "ancillary_services": {
          "afrr_plus": {
            "can_provide": [1, 1, 1, 1, 1, 1],
            "expected_activation_profit": [80, 85, 88, 90, 87, 82]
          },
          "afrr_minus": {
            "can_provide": [1, 1, 1, 1, 1, 1],
            "expected_activation_profit": [75, 80, 83, 85, 82, 78]
          }
        }
      },
      {
        "name": "CHP1",
        "type": "chp",
        "properties": {
          "gas_input": 8.0,
          "el_output": 3.0,
          "heat_output": 4.0,
          "is_binary": true,
          "min_power": 0.5
        },
        "schedule": {
          "min_continuous_run_hours": 2.0,
          "max_hours_per_day": 18.0,
          "max_starts_per_day": 3,
          "can_run": [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,0,0,0,0,0,0,0,0],
          "must_run": null
        },
        "ancillary_services": {
          "mfrr_plus": {
            "can_provide": [0, 1, 1, 1, 1, 0],
            "expected_activation_profit": [0, 58, 62, 60, 55, 0]
          }
        }
      },
      {
        "name": "HeatAccumulator1",
        "type": "heat_accumulator",
        "properties": {
          "capacity": 5.0,
          "max_power": 2.0,
          "efficiency": 0.98,
          "initial_soc": 0.6,
          "loss_rate": 0.001
        }
      },
      {
        "name": "HeatDemand1",
        "type": "heat_demand",
        "properties": {
          "min_demand_profile": [1.5,1.4,1.3,1.2,1.2,1.3,1.5,1.8,2.0,2.2,2.3,2.4,2.4,2.3,2.2,2.1,2.0,2.2,2.5,2.8,2.6,2.2,1.9,1.7,1.5,1.4,1.3,1.2,1.2,1.3,1.5,1.8,2.0,2.2,2.3,2.4,2.4,2.3,2.2,2.1,2.0,2.2,2.5,2.8,2.6,2.2,1.9,1.7,1.5,1.4,1.3,1.2,1.2,1.3,1.5,1.8,2.0,2.2,2.3,2.4,2.4,2.3,2.2,2.1,2.0,2.2,2.5,2.8,2.6,2.2,1.9,1.7,1.5,1.4,1.3,1.2,1.2,1.3,1.5,1.8,2.0,2.2,2.3,2.4,2.4,2.3,2.2,2.1,2.0,2.2,2.5,2.8,2.6,2.2,1.9,1.7],
          "max_demand_profile": [1.5,1.4,1.3,1.2,1.2,1.3,1.5,1.8,2.0,2.2,2.3,2.4,2.4,2.3,2.2,2.1,2.0,2.2,2.5,2.8,2.6,2.2,1.9,1.7,1.5,1.4,1.3,1.2,1.2,1.3,1.5,1.8,2.0,2.2,2.3,2.4,2.4,2.3,2.2,2.1,2.0,2.2,2.5,2.8,2.6,2.2,1.9,1.7,1.5,1.4,1.3,1.2,1.2,1.3,1.5,1.8,2.0,2.2,2.3,2.4,2.4,2.3,2.2,2.1,2.0,2.2,2.5,2.8,2.6,2.2,1.9,1.7,1.5,1.4,1.3,1.2,1.2,1.3,1.5,1.8,2.0,2.2,2.3,2.4,2.4,2.3,2.2,2.1,2.0,2.2,2.5,2.8,2.6,2.2,1.9,1.7]
        }
      },
      {
        "name": "GridImport",
        "type": "electricity_import",
        "properties": {
          "price": [30,28,26,24,22,23,25,28,32,38,42,45,48,50,52,50,48,45,42,55,65,70,68,60,55,50,45,40,35,33,32,35,38,42,46,50,53,55,57,56,54,52,50,58,68,75,73,65,60,55,50,45,40,38,37,40,43,47,51,55,58,60,62,61,59,57,55,63,73,80,78,70,65,60,55,50,45,43,42,45,48,52,56,60,63,65,67,66,64,62,60,68,78,85,83,75],
          "max_import": 8.0
        }
      },
      {
        "name": "GridExport",
        "type": "electricity_export",
        "properties": {
          "price": [30,28,26,24,22,23,25,28,32,38,42,45,48,50,52,50,48,45,42,55,65,70,68,60,55,50,45,40,35,33,32,35,38,42,46,50,53,55,57,56,54,52,50,58,68,75,73,65,60,55,50,45,40,38,37,40,43,47,51,55,58,60,62,61,59,57,55,63,73,80,78,70,65,60,55,50,45,43,42,45,48,52,56,60,63,65,67,66,64,62,60,68,78,85,83,75],
          "max_export": 5.0
        }
      },
      {
        "name": "GasSupply",
        "type": "gas_import",
        "properties": {
          "price": [25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0, 25.0],
          "max_import": 10.0
        }
      }
    ]
    }
  ],
  "timespan": {
    "period_start": "2025-11-06T00:00:00+01:00",
    "period_end": "2025-11-07T00:00:00+01:00",
    "resolution": "15min"
  },
  "market_forecasts": {
    "ancillary_services": {
      "afrr_plus": {
        "max_accepted_price_forecast": [15.0, 18.0, 22.0, 25.0, 23.0, 16.0],
        "period_duration_hours": 4
      },
      "afrr_minus": {
        "max_accepted_price_forecast": [12.0, 15.0, 18.0, 20.0, 19.0, 13.0],
        "period_duration_hours": 4
      },
      "mfrr_plus": {
        "max_accepted_price_forecast": [20.0, 24.0, 28.0, 32.0, 30.0, 22.0],
        "period_duration_hours": 4
      },
      "mfrr_minus": {
        "max_accepted_price_forecast": [18.0, 22.0, 26.0, 29.0, 27.0, 20.0],
        "period_duration_hours": 4
      }
    }
  },
  "opportunity_costs": {
    "global": 5.0
  },
  "optimization_config": {
    "max_bid_steps": 10,
    "objective": "expected_profit",
    "time_limit_seconds": 300
  }
}
```

### 5.2 Example: Device Planning Request

**Note:** Day-ahead prices are now included in market device properties (see section 5.1 for full site definition with market devices).

**Note (hosted service):** the example below uses the operational contract (15-minute resolution, locked reservations) and is rejected by the hosted investment service. For an investment request see the request body in section 3.2 and the configuration in 3.2.1.

```json
{
  "sites": [
    {
      /* Same site definition as in section 5.1 - includes market devices with prices */
    }
  ],
  "timespan": {
    "period_start": "2025-11-06T00:00:00+01:00",
    "period_end": "2025-11-07T00:00:00+01:00",
    "resolution": "15min"
  },
  "locked_reservations": {
    "afrr_plus": {
      "capacity": [0, 0, 3.0, 2.5, 0, 0],
      "devices": ["Battery1"]
    },
    "mfrr_plus": {
      "capacity": [0, 0, 0, 0, 2.0, 0],
      "devices": ["CHP1"]
    }
  },
  "optimization_config": {
    "objective": "maximize_da_revenue",
    "time_limit_seconds": 300
  }
}
```

---

**Document Status:** Draft
**Last Updated:** 2026-11-30
**Version:** 1.5 (API 1.5)
