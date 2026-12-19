# Beach Situation

Streamlit app that shows the current weather at a beach: temperature, wind speed, UV index
and weather condition, with the beach's location on a map.

Beaches are registered in the app itself (name, latitude, longitude) and stored in a local
SQLite database. The weather comes from [WeatherAPI.com](https://www.weatherapi.com/),
through RapidAPI.

> Status: MVP (July 2023).

## Features

- **Home page** (`index.py`): pick a beach in the sidebar to see a table with the current
  conditions and a map (OpenStreetMap, via Plotly) centred on the beach.
- **Beaches page** (`pages/Beaches.py`): form to register a new beach.

The interface is in Portuguese.

## Structure

```text
index.py            home page: beach selector, weather table and map
pages/Beaches.py    form to register beaches
get_weather.py      WeatherAPI call (current conditions for a latitude/longitude)
beaches.db          SQLite database with the "beaches" table (beach_name, lat, lon)
requirements.txt    pinned dependencies
```

## Tools

Python, Streamlit, pandas, Plotly, SQLite, Requests, WeatherAPI (RapidAPI).

## How to run

```bash
python -m venv venv
venv\Scripts\activate        # Windows; on Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
```

You need a RapidAPI key with access to WeatherAPI.com. Set it in the `RAPIDAPI_KEY`
environment variable before starting the app:

```bash
set RAPIDAPI_KEY=your_key            # Windows (cmd); PowerShell: $env:RAPIDAPI_KEY="your_key"
export RAPIDAPI_KEY=your_key         # Linux/macOS
streamlit run index.py
```

## Author

Marcio Bouhid — [GitHub](https://github.com/mbouhid) · [LinkedIn](https://www.linkedin.com/in/marciobouhid/)

## License

GPL-3.0 — see [LICENSE](LICENSE).
