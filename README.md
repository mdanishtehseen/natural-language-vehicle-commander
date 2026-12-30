# Natural Language Vehicle Commander (NLVC)

Drive a simulated car by typing plain English. A locally hosted LLM turns each command into structured JSON, and a control loop applies it to a vehicle in the [CARLA](https://carla.org/) simulator.

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![CARLA](https://img.shields.io/badge/CARLA-0.9.14+-orange)
![Ollama](https://img.shields.io/badge/LLM-Ollama%20%7C%20Llama3-purple)
![Gradio](https://img.shields.io/badge/UI-Gradio%206-yellow)
![License](https://img.shields.io/badge/License-MIT-green)

The LLM runs through Ollama on your own machine, so there are no API keys and commands are not sent to a cloud service.

## How it works

```
"Turn left slowly"
      │
      ▼
llm_parser.py        Llama 3 returns {"intent": "turn_left", "speed_target": 10, "urgency": "normal"}
      │              and the parser validates it
      ▼
vehicle_control.py   5 Hz background loop maps the intent to throttle=0.067, steer=-0.3, brake=0.0
      │
      ▼
carla_client.py      Applies carla.VehicleControl to the car and streams camera frames back
      │
      ▼
app.py               Gradio page with the live camera feed, command chat, speed and position
```

The control loop runs in its own thread and keeps applying the latest intent, so the car keeps moving while the LLM works on the next command.

## Commands

The LLM must answer with one JSON object:

| Field | Values |
|---|---|
| `intent` | `drive`, `stop`, `turn_left`, `turn_right`, `reverse`, `unknown` |
| `speed_target` | Integer from 0 to 120 (km/h) |
| `urgency` | `normal` or `immediate` |

Each intent maps to a fixed control action:

| Example | Parsed intent | Action |
|---|---|---|
| "Drive forward at 40 km/h" | `drive`, 40 | Throttle 0.267, no steering |
| "Turn left slowly" | `turn_left`, 10 | Throttle 0.067, steer -0.3 |
| "Turn right and speed up to 60" | `turn_right`, 60 | Throttle 0.4, steer +0.3 |
| "Go in reverse" | `reverse`, 10 | Throttle 0.067 in reverse gear |
| "Stop the car" | `stop`, normal | Brake 0.5 |
| "Hit the brakes right now!" | `stop`, immediate | Brake 1.0 |
| "Fly to the moon" | `unknown` | Throttle, steering and brake all released, so the car coasts |

The parsed intents above are the expected output. The LLM's answer can vary between runs.

## When something goes wrong

| Problem | Behavior |
|---|---|
| The LLM returns invalid JSON or values outside the schema | Full brake |
| Ollama is offline or takes longer than 120 s | Full brake |
| CARLA is not reachable within 10 s | The page shows a connection error |
| You disconnect or close the app | The car brakes, then the car and camera are removed from CARLA |

## Setup

You need:

- Python 3.10 or newer, in a version supported by your CARLA release
- [CARLA](https://github.com/carla-simulator/carla/releases) 0.9.14 or newer
- [Ollama](https://ollama.com)
- A GPU with enough memory to run CARLA and an 8B model at the same time

```bash
git clone https://github.com/mdanishtehseen/natural-language-vehicle-commander.git
cd natural-language-vehicle-commander

python -m venv venv
source venv/bin/activate        # Linux
venv\Scripts\activate           # Windows

pip install -r requirements.txt
ollama pull llama3:8b
```

The CARLA Python API is not in `requirements.txt` because its version must match your simulator. Install it from the `PythonAPI/carla/dist` folder of your CARLA download.

## Run

1. Start CARLA with `./CarlaUE4.sh` (Linux) or `CarlaUE4.exe` (Windows). NLVC connects to `localhost:2000`.
2. Make sure Ollama is running (`ollama serve`).
3. Start the app with `python app.py`.
4. Open `http://localhost:7860`, click **Connect**, and type a command.

The first command can take a minute or more while Ollama loads the model. The app listens on all network interfaces, so other devices on your network can open it too.

To test the parser without CARLA, run `python engine/llm_parser.py`.

## Project structure

```
natural-language-vehicle-commander/
├── app.py                   # Gradio interface
├── engine/
│   ├── llm_parser.py        # Ollama requests and JSON validation
│   ├── vehicle_control.py   # Intent-to-control mapping and control loop
│   └── carla_client.py      # Connection, vehicle, camera and cleanup
├── prompts/
│   └── system_prompt.txt    # Output rules and few-shot examples
└── requirements.txt
```

## Limitations

- **Speed is approximate.** `speed_target` sets a fixed throttle, with no feedback from the car's real speed, so the car may settle above or below the target.
- **Turns are not navigation.** The car keeps steering until the next command. It does not follow lanes, stop at junctions or avoid obstacles.
- **One command, one action.** Each command produces a single intent, so "turn left, then stop" is not carried out as two steps.

## Status

Implemented: command parsing, vehicle control, camera feed and web interface.

Next: closed-loop speed control, automated tests and a demo recording.

## License

[MIT](LICENSE)
