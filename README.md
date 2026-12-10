# Weather MCP Server

A small [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server that gives Claude live weather data from the US National Weather Service (NWS). Once connected to Claude for Desktop, you can toggle the **weather** connector on and ask weather questions that are answered from real, current data.

> **Note:** The NWS API only covers **US locations**. Questions about places outside the US will return an error.

## Features

| Tool | What it does |
|------|--------------|
| `get_alerts(state)` | Returns active weather alerts for a US state (two-letter code, e.g. `TX`, `CA`) |
| `get_forecast(latitude, longitude)` | Returns the next 5 forecast periods for a location (temperature, wind, description) |

Claude works out the latitude and longitude for place names itself, so you can simply ask "What's the forecast for Sacramento?".

## Requirements

- Python 3.10 or higher
- [uv](https://docs.astral.sh/uv/) (Python project manager)
- Python MCP SDK 2.0.0 or higher
- [Claude for Desktop](https://claude.ai/download), updated to the latest version

## Installation

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
cd YOUR_REPO

python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS / Linux

pip install uv
uv add --active "mcp[cli]"
```

## Run the server

```bash
uv run --active weather.py
```

The server uses **STDIO**, so it prints nothing and appears to "hang". That is normal: it is waiting for messages from Claude. Press `Ctrl+C` to stop it.

## Connect to Claude for Desktop

1. Open Claude for Desktop and go to **Settings -> Developer -> Edit Config**. This opens the correct `claude_desktop_config.json`.
2. Add the server under `mcpServers`:

```json
{
  "mcpServers": {
    "weather": {
      "command": "C:\\ABSOLUTE\\PATH\\TO\\PROJECT\\venv\\Scripts\\python.exe",
      "args": [
        "C:\\ABSOLUTE\\PATH\\TO\\PROJECT\\weather.py"
      ]
    }
  }
}
```

3. Use **absolute paths**. On Windows, use double backslashes (`\\`) or forward slashes (`/`). On macOS/Linux, the Python path is `venv/bin/python`.
4. Fully quit Claude for Desktop (including from the system tray) and reopen it.
5. In a chat, click the **+** icon, hover over **Connectors**, and toggle **weather** on.

## Example questions

- What's the weather forecast for Sacramento?
- Are there any active weather alerts in Texas?
- Compare the forecast for Seattle and Denver.
- Will it be windy in Miami this weekend?

Claude asks for your permission before running a tool. Click **Allow**.

## How it works

1. You ask a weather question with the connector on.
2. Claude reads the tool descriptions and picks `get_forecast` or `get_alerts`.
3. `weather.py` calls the NWS API and formats the result.
4. Claude turns that data into a natural-language answer.

The `USER_AGENT` constant in `weather.py` is a label sent with every request. The NWS API asks every app to identify itself. You can change it to your own app name, ideally with a contact email.

## Project structure

```
.
├── weather.py        # the MCP server and its tools
├── pyproject.toml    # project and dependency definition
└── README.md
```

## Troubleshooting

- **Weather does not appear under Connectors:** check that the JSON is valid, the paths are absolute, and you fully quit and reopened Claude.
- **Server shows as failed:** open **Settings -> Developer** and use **Open Logs Folder**, then read `mcp-server-weather.log`.
- **"Unable to fetch forecast data":** the location is probably outside the US.
- **Never use `print()` in this server.** It writes to stdout and corrupts the MCP messages. Use the `logging` module instead.

## Data source

Weather data comes from the [National Weather Service API](https://www.weather.gov/documentation/services-web-api).
