# SMHI fire risk: backend

A fork of [home-assistant/core](https://github.com/home-assistant/core) by Group 4 (DAT266) from upstream commit `f5f0f8c`. The backend exposes SMHI's fire risk data as a Home Assistant entity.

## Changes

- **Fire risk sensor** `sensor.<name>_fire_risk`:
  - State: a risk category from `very_low` to `extreme`.
  - Attributes: the current fire indexes `latitude`/`longitude` and a daily `forecast` and `hourly_forecast`. 
- **Missing fire data** previously could lead to the Smhi integration failing. Now instead makes the fire entities unavailable. The fire entities recover on the next update.
- **Cleanups:**
  - The weather-entity workaround for fire data was replaced by the sensor.
  - Duplicate constants and unused strings were removed.
  - Forecast helpers in `weather.py` were split out.

## Run and test

```bash
script/setup
python3 -m script.translations develop --integration smhi
uv run --no-sync pytest tests/components/smhi
python3 -m homeassistant -c ./config
```

## Limitations

- **Outside the fire season, SMHI sends no risk category,** so the state is `unknown`. For example, as of writing this there is no fire data in December.
- **There is no fire entity type in Home Assistant,** so the forecasts are sensor attributes rather than `weather.get_forecasts` data.
