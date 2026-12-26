# NiNO Home

**A voice, vision and memory companion robot built on the ESP32-P4.**

NiNO listens for **"Ok Nino"**, recognizes who is in front of it, answers out loud, remembers past conversations, runs reminders, turns its head and shows emotions on two OLED eyes.

The project has two parts that work together over your local network:

| Part | Folder | Runs on | Responsible for |
| --- | --- | --- | --- |
| **Firmware** | [`main/`](main) | ESP32-P4 Function EV Board | Wake word, microphone, speaker, camera stream, eyes, servos, touch, Wi-Fi setup |
| **Server** | [`server/`](server) | Windows or Linux PC | Face recognition, emotion, speech-to-text, LLM replies, memory, alarms, text-to-speech, web UI |

---

## Contents

- [Features](#features)
- [How it works](#how-it-works)
- [Hardware](#hardware)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [Using NiNO](#using-nino)
- [Configuration](#configuration)
- [Serial console](#serial-console)
- [API reference](#api-reference)
- [Repository layout](#repository-layout)
- [Tests](#tests)
- [Troubleshooting](#troubleshooting)
- [Security and privacy](#security-and-privacy)
- [Documentation](#documentation)

---

## Features

| Area | What NiNO does |
| --- | --- |
| **Wake word** | On-device "Ok Nino" detection using a custom microWakeWord model |
| **Conversation** | Speech-to-text, a local LLM through Ollama, spoken replies, and follow-up questions without repeating the wake word |
| **Face recognition** | YuNet detection and SFace embeddings; enroll from the web page or by voice |
| **Emotion** | AWS Rekognition, with an optional local model as fallback; shown on the eyes |
| **Memory** | Optional PostgreSQL storage for conversations, long-term facts and daily summaries, per person |
| **Alarms** | Set, list and cancel by voice; medical reminders repeat until acknowledged |
| **Live information** | Weather for the robot's saved location, and football scores |
| **Eyes** | Two OLED displays with idle, listening, thinking and emotion animations |
| **Head motion** | Pan and tilt servos: motion during speech, on-board face tracking, 360° spin, record and play |
| **Touch** | A touch warning interrupts speech, which then resumes where it stopped |
| **Music** | HTTP-controlled audio streaming with play, pause, resume and stop |
| **Setup** | Wi-Fi provisioning over Bluetooth LE, HTTP or the serial console |
| **Multiple robots** | One server can discover and manage several robots on the same network |

---

## How it works

```mermaid
flowchart LR
    subgraph Robot["ESP32-P4 robot"]
        MIC[Microphone] --> WAKE["Wake word: Ok Nino"]
        WAKE --> REC[Record question]
        CAM[USB camera] --> STREAM[MJPEG stream]
        SPK[Speaker]
        EYES[OLED eyes]
        SERVO[Pan / tilt servos]
    end

    subgraph PC["PC server, port 8000"]
        STT[Speech-to-text] --> ROUTE[Route or LLM]
        ROUTE --> TTS[Text-to-speech]
        VISION[Face + emotion]
        VISION --> ROUTE
        DB[(PostgreSQL, optional)] <--> ROUTE
        ALARM[Alarms]
        UI[Web UI]
    end

    REC -- "WAV over WebSocket" --> STT
    TTS -- "JSON + WAV" --> SPK
    TTS -- "expression" --> EYES
    STREAM --> VISION
    ALARM -- "POST /play_wav" --> SPK
    ROUTE -- "POST /servo/360" --> SERVO
```

### A spoken question, step by step

1. You say **"Ok Nino"**. Detection runs entirely on the board.
2. The board beeps, and the eyes switch to *listening*.
3. The board records until you stop talking, up to 10 seconds. The end-of-speech pause adapts between 500 and 1500 ms.
4. The recording goes to the PC over a WebSocket, and the eyes switch to *thinking*.
5. The PC identifies the person on camera and transcribes the question.
6. The question goes to a matching route, such as volume, alarm, weather or recap. Anything else goes to the LLM.
7. The PC sends back an eye expression and a WAV reply, which the board plays.
8. After a conversational reply, the microphone reopens so you can continue without the wake word.

More detail: [voice query flow](docs/VOICE_QUERY_FLOW.md), [firmware flow](docs/FIRMWARE_FLOW.md) and [server flow](docs/SERVER_FLOW.md).

---

## Hardware

| Component | Details |
| --- | --- |
| **Board** | ESP32-P4 Function EV Board with 16 MB flash and PSRAM; the on-board ESP32-C6 provides Wi-Fi and Bluetooth LE |
| **USB hub** | Powered hub on **J18**, shared by the camera, microphone and servo adapter |
| **Camera** | USB UVC webcam with MJPEG; the firmware targets 320×240 at 15 fps |
| **Microphone** | Seeed ReSpeaker USB 4-mic; falls back to the on-board ES8311 microphone if it is not available |
| **Speaker** | Connected to the board's ES8311 audio output |
| **Servos** | 2 × ROBOTIS Dynamixel AX through a U2D2 adapter: **ID 1 = tilt**, **ID 2 = pan**, 1 Mbps |
| **Eyes** | 2 × Waveshare 1.27" SSD1351 OLED, 128×96 |
| **Touch** | QT2120 capacitive sensor, I2C address `0x1C` |
| **Button** | Momentary push button to GND |

### Pin map

| Function | GPIO |
| --- | --- |
| OLED clock (shared) | 23 |
| OLED data (shared) | 22 |
| OLED DC (shared) | 21 |
| OLED reset (shared) | 20 |
| OLED chip select, left / right eye | 32 / 33 |
| Touch I2C, SDA / SCL | 7 / 8 |
| Push button (active low) | 48 |

> [!WARNING]
> Do not connect buttons to GPIO 7, 8, 9–13 or 53. The board uses them for I2C, audio and the speaker amplifier.

<details>
<summary><b>Optional: connect the USB microphone to the GPIO header</b></summary>

The microphone uses the J18 hub by default. To use the 40-pin header instead, run `idf.py menuconfig`, open **USB-4-Mic** and enable **USB mic on GPIO header**. The default pins are D− = GPIO 24 and D+ = GPIO 25, plus 5V and GND.

See [USB 4-mic integration](docs/USB-4MIC-INTEGRATION.md) for wiring.

</details>

---

## Requirements

**Firmware**

- [ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/latest/esp32p4/get-started/) **5.5 or newer** (the lock file uses 5.5.2)
- Internet access for the first build, which downloads the managed components

**Server**

- Python **3.10 or newer**
- [Ollama](https://ollama.com) with the `qwen2.5:1.5b` model
- The robot and PC on the same local network

**Optional services**

| Service | Used for | Without it |
| --- | --- | --- |
| ElevenLabs API key | Cloud speech-to-text and text-to-speech | Local Whisper, and Piper, Windows SAPI or espeak-ng |
| PostgreSQL | Conversation memory and summaries | Voice still works, but without long-term memory |
| AWS credentials | Emotion recognition with Rekognition | The local model is used if its weights are installed |
| API-Football key | Live football scores | Live scores are unavailable |

---

## Quick start

### 1. Clone the repository

```bash
git clone https://github.com/chakri9133/Nino-Home.git
cd Nino-Home
```

> [!TIP]
> On Windows, clone into a short path such as `C:\esp\Nino-Home`. Long paths can break ESP-IDF builds.

### 2. Build and flash the firmware

Open an ESP-IDF terminal in the project folder:

```bash
idf.py set-target esp32p4
idf.py build
idf.py -p PORT flash monitor
```

Replace `PORT` with your serial port, such as `COM5` or `/dev/ttyUSB0`. Press `Ctrl+]` to leave the monitor.

### 3. Connect the robot to Wi-Fi

**With the serial console:**

```text
wifi mode sta
wifi connect <SSID> <PASSWORD>
wifi status
```

If a name or password contains spaces, put it in double quotes.

**With Bluetooth LE:** a robot with no saved network plays a setup prompt and advertises as **NINO - HOME**. Send the network details from the companion app or any GATT client, as described in [Wi-Fi provisioning](docs/WIFI_PROVISION.md).

Note the robot's IP address from `wifi status`. You need it in step 5.

### 4. Install the server

**Windows (PowerShell):**

```powershell
cd server
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
ollama pull qwen2.5:1.5b
```

**Linux:**

```bash
cd server
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
ollama pull qwen2.5:1.5b
```

Edit `server/.env` with your own settings. See [Configuration](#configuration).

### 5. Run the server

From the `server` folder, with the virtual environment active:

```bash
python app.py --camera-source http://<ROBOT_IP>/stream --esp-play-wav-url http://<ROBOT_IP>/play_wav
```

Open **<http://localhost:8000>**. You should see the live camera picture.

The server also searches the network for robots using mDNS and UDP, so later runs may work with just `python app.py`.

### 6. Connect voice

In the robot's serial console, enter the **PC's** LAN address, not the robot's:

```text
voice connect <PC_IP> 8000
voice status
```

Say **"Ok Nino"**, wait for the beep, then ask a question.

### 7. Optional: enable memory

On Linux, with PostgreSQL installed:

```bash
cd server
bash scripts/init_memory_db.sh
```

On Windows, create a database and user yourself, then apply the schema:

```powershell
psql "<DATABASE_URL>" -f scripts/memory_schema.sql
```

Set `DATABASE_URL` in `server/.env` and restart the server. `http://localhost:8000/api/status` should then report the memory service as ready.

---

## Using NiNO

### Things to say

| Say | Result |
| --- | --- |
| "What's the weather?" | Current conditions for the robot's saved location |
| "Remind me to take my medicine at 8 PM" | Creates a medical reminder that needs a yes or no |
| "Set the volume to 60" | Changes the speaker volume |
| "Who am I?" | Answers using live face recognition |
| "What did we talk about?" | Recaps your earlier conversations (needs memory and a recognized face) |
| "Do a 360" | Spins the head |
| "Tell me a joke" | Tells a joke |
| "Goodbye" | Ends the conversation |

More examples: [test questions](docs/TEST_QUESTIONS.md).

### Enroll a face

- **Web page:** enter a name at <http://localhost:8000>, look at the camera and register.
- **By voice:** when an unknown face stays in view for about three seconds, NiNO asks for a name and captures the samples. See [voice face registration](docs/VOICE_FACE_REGISTRATION.md).

### Web pages

| Address | Purpose |
| --- | --- |
| `http://localhost:8000` | Live camera, robot selection, face registration, alarms and status |
| `http://localhost:8000/actions` | Record, edit and play servo motions |

### Push button

| Press | Action |
| --- | --- |
| Double press | Plays the demo clip |
| Triple press | **Erases the saved Wi-Fi details** and starts Bluetooth setup |

### Startup sounds

| Situation | Clip |
| --- | --- |
| No saved network | `NiNO-Home_Wifi.wav` (setup prompt) |
| Connected to Wi-Fi | `WIFI.wav`, then `Hello-home.wav` |
| Could not join the network | `Wifi_Unable.wav` |

---

## Configuration

Settings are applied in this order, with the first one found taking priority:

1. Command-line options. Run `python app.py --help` for the full list.
2. Environment variables and `server/.env`
3. `server/server_config.json` (optional)

### Common settings

| Variable | Default | Purpose |
| --- | --- | --- |
| `CAMERA_SOURCE` | `auto` | Robot stream URL or a local camera number |
| `ESP_PLAY_WAV_URL` | Derived from the camera URL | Where spoken audio is sent |
| `CAMERA_ROTATION` | None | `cw90`, `ccw90` or `180` |
| `VOICE_WS_URL` | Detected | Voice address the server gives the robot |
| `NINO_SERVER_LAN_HOST` | Detected | The PC's LAN address, if detection picks the wrong one |
| `OLLAMA_URL` | `auto` | Ollama endpoint; `auto` prefers a GPU instance on port 11435 |
| `OLLAMA_MODEL` | `qwen2.5:1.5b` | Language model |
| `ELEVENLABS_API_KEY` | None | Enables cloud speech |
| `STT_PROVIDER` | Automatic | `elevenlabs` or `whisper` |
| `TTS_PROVIDER` | Automatic | `elevenlabs`, `piper`, `sapi` or `local` |
| `DATABASE_URL` | None | PostgreSQL address; enables memory |
| `MEMORY_SUMMARY_CRON` | `0` | Set to `1` for daily conversation summaries |
| `EMOTION_BACKEND` | `auto` | `auto`, `aws` or `local` |
| `FACE_MATCH_THRESHOLD` | `0.44` | Higher is stricter |
| `FACE_REG_ENABLED` | `1` | Ask unknown people for their name |
| `VOICE_CONTINUE_LISTEN` | `1` | Reopen the microphone after a reply |
| `FOOTBALL_API_KEY` | None | Live football scores |
| `NINO_DISCOVERY_ENABLED` | `1` | Find robots on the network |

[`server/.env.example`](server/.env.example) and the [server guide](server/README.md) cover the remaining settings.

### Files you need to add yourself

These are not in the repository because they are large or private:

| File | Needed for |
| --- | --- |
| `server/.env` | Your settings and API keys; copy it from `.env.example` |
| `server/models/*.onnx` | Piper speech; download steps are in the [server guide](server/README.md#piper-local-tts-fallback) |
| `server/emotion-aws-local/drgm_convnextv2l_fer7/model.safetensors` | Local emotion model; see [emotion integration](docs/SERVER_INTEGRATION.md) |

The YuNet and SFace face models are included. Other files in `server/data/`, such as registered faces and logs, are created while the server runs.

### Multiple robots

Give each robot its own ID from its serial console:

```text
device id nino-01
```

The server discovers robots on the local network, and you can choose the active one on the web page. To list robots by hand, copy [`server/data/devices.example.json`](server/data/devices.example.json) to `server/data/devices.json`. The server rebuilds its device list from discovery at startup, so robots that do not answer may be removed. See [multiple robots](docs/multires.md).

---

## Serial console

| Command | Action |
| --- | --- |
| `wifi mode <ap\|sta\|both>` | Set the Wi-Fi mode |
| `wifi connect <ssid> [password]` | Save the network and connect |
| `wifi disconnect` / `wifi status` | Disconnect, or show the connection |
| `voice connect <PC_IP> [port]` | Save and lock the server address |
| `voice unlock` | Let the server update the address automatically |
| `voice wake <on\|off>` | Turn the wake word on or off |
| `voice status` | Show wake word, microphone and server address |
| `device id [id]` | Show or set the robot ID |
| `speaker volume [0-100]` | Show or set the volume |
| `eye <name>` | Show an expression, such as `idle`, `happy` or `thinking` |
| `track <on\|off\|status>` | Control on-board face tracking |
| `servo status` | Show the servo state |
| `servo 360` or `360` | Spin the head |
| `dinner` / `bday` | Play a demo clip with head motion |
| `cpu_dump` | Show CPU use by task |

---

## API reference

### Robot (port 80)

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/` | Information page |
| GET | `/stream` | Live MJPEG video |
| GET | `/snapshot.jpg` | One camera frame |
| GET | `/status` | Robot status as JSON |
| GET | `/ws/status` | Status over WebSocket |
| POST | `/play_wav` | Play a WAV file, up to 384 KB |
| POST | `/eye/expression` | Set the eyes: `{"expression": "happy"}` |
| GET, POST | `/speaker/volume` | Read or set the volume: `{"volume": 60}` |
| GET, POST | `/face/track` | Read or set face tracking: `{"enabled": true}` |
| POST | `/servo/360` | Spin the head |
| GET | `/servo/position` | Read the servo positions |
| POST | `/servo/record`, `/servo/goal`, `/servo/play` | Record, move and play motions |
| POST | `/music/play` | Stream music: `{"url": "http://..."}` |
| POST | `/music/pause`, `/music/resume`, `/music/stop` | Control music |
| GET | `/music/status` | Music state |
| WS | `/ws/audio-stream` | Push live audio to the speaker |
| POST | `/demo` | Play the demo clip: `{"play": true}` |
| GET, POST | `/device/name` | Read or set the display name |
| POST | `/api/wifi/config` | Save Wi-Fi details |
| GET | `/api/wifi/status` | Wi-Fi setup state |

The robot also advertises the mDNS service `_nino._tcp` on port 80. Its host name comes from its device ID, for example `nino-01.local`.

<details>
<summary><b>Optional headers for <code>POST /play_wav</code></b></summary>

| Header | Purpose |
| --- | --- |
| `X-Nino-Eye-Expression` | Expression to show during playback |
| `X-Nino-Prompt-Ack` | `1` opens the microphone after playback |
| `X-Nino-Prompt-Ack-Chime` | `0` skips the beep before listening |
| `X-Nino-Voice-Ws-Url` | Server voice address for the robot to use |

</details>

### Server (port 8000)

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/`, `/actions` | Web pages |
| GET | `/video_feed`, `/snapshot.jpg` | Annotated video, or a single frame |
| GET | `/api/status` | Full system status |
| GET | `/api/latency-log` | Voice timing history |
| GET | `/api/memory/stats` | Memory row counts |
| GET | `/api/weather` | Weather for a robot's location |
| POST | `/api/register`, `/api/retrain` | Register a face, or rebuild from saved samples |
| POST | `/api/camera`, `/api/camera/orientation` | Change the camera source or rotation |
| GET, DELETE | `/api/alarms` | List or cancel all alarms |
| DELETE | `/api/alarms/{alarm_id}` | Cancel one alarm |
| POST | `/api/alarms/{alarm_id}/ack` | Answer a medical reminder: `{"response": "yes"}` |
| GET | `/api/devices` | List robots |
| POST | `/api/devices/discover` | Search for robots |
| POST | `/api/device` | Choose the active robot |
| POST | `/api/devices/{device_id}/location` | Save a robot's location for weather |
| POST | `/api/devices/{device_id}/network` | Save a robot's Wi-Fi details |
| GET | `/api/servo/position` | Read the servo positions |
| POST | `/api/servo/record`, `/api/servo/goal`, `/api/servo/play` | Forward motion commands to the robot |
| WS | `/voice-query`, `/ws/voice` | Voice conversation |

With the server running, interactive API documentation is at <http://localhost:8000/docs>.

---

## Repository layout

```text
Nino-Home/
├── main/                      ESP32-P4 firmware
│   ├── main.c                 Startup, Wi-Fi, camera, HTTP API, console
│   ├── voice_wake.cpp         Wake word task
│   ├── mww_detector.cpp       "Ok Nino" model inference
│   ├── voice_assist.c         Speech recording and end-of-speech detection
│   ├── voice_ws_client.c      Voice connection to the server
│   ├── usb_mic.c, mic_input.c Microphone input and fallback
│   ├── audio_playback.c       Speaker output
│   ├── audio_queue.c          Playback queue and priorities
│   ├── music_stream.c         Music streaming
│   ├── nino_eye.c, ssd1351.c  Eye animations and display driver
│   ├── servo_*.c              Servo driver, motion, record and play
│   ├── face_detect.cpp        On-board face detection
│   ├── face_tracker.c         Head tracking
│   ├── touch_sensor.c         Touch input
│   ├── push_buttons.c         Button input
│   └── wifi_prov_ble.c        Bluetooth Wi-Fi setup
├── components/                Audio front end for the wake word model
├── server/                    Python server
│   ├── app.py                 Web app and entry point
│   ├── voice_service.py       Speech-to-text and request routing
│   ├── llm_service.py         Ollama replies
│   ├── tts_service.py         Speech output
│   ├── face_service.py        Face recognition
│   ├── emotion_service.py     Emotion recognition
│   ├── memory_service.py      PostgreSQL memory
│   ├── alarm_service.py       Alarms and reminders
│   ├── device_discovery.py    Robot discovery
│   ├── scripts/               Database and Ollama setup
│   └── test_*.py              Tests
├── docs/                      Design notes and guides
├── tools/                     Build helper
├── ok_nino_v6.*, ok_nino_v7.* Wake word models (the firmware uses v6)
├── partitions.csv             16 MB flash layout
└── sdkconfig.defaults*        Default build settings
```

---

## Tests

From the `server` folder, with the virtual environment active:

```bash
python -m unittest discover -v -p "test_*.py"
```

---

## Troubleshooting

<details>
<summary><b>Nothing happens after "Ok Nino"</b></summary>

- Run `voice status`. The wake word should be `on`, and the voice URL must not be `(not set)`.
- If the URL is missing, run `voice connect <PC_IP> 8000` using the PC's address.
- The wake word starts only after the startup greeting finishes.
- If there is a beep but no reply, allow inbound TCP port **8000** through the PC's firewall.

</details>

<details>
<summary><b>The USB microphone is not used</b></summary>

- `voice status` shows whether the USB microphone or the on-board fallback is active.
- Use a powered hub on J18 and reconnect the microphone.
- If it is wired to the GPIO header, enable that option in `menuconfig` and flash again.

</details>

<details>
<summary><b>No camera picture</b></summary>

- Open `http://<ROBOT_IP>/snapshot.jpg`. If that fails, check the camera and the powered USB hub.
- If it works, check the camera source on the web page or the `--camera-source` option.

</details>

<details>
<summary><b>Faces are missed or confused</b></summary>

- Register more samples with different angles and lighting.
- Wrong names: raise `FACE_MATCH_THRESHOLD` slightly.
- Known people not recognized: lower it slightly.

</details>

<details>
<summary><b>Replies are slow</b></summary>

- Check that Ollama is running and using the GPU. On Linux, `server/scripts/start_ollama_gpu.sh` starts a GPU instance.
- Local Whisper is slow on a CPU. Use a smaller `WHISPER_MODEL`, or set `ELEVENLABS_API_KEY`.
- `/api/latency-log` shows the time taken by each step.

</details>

<details>
<summary><b>Memory is not ready</b></summary>

- Check that PostgreSQL is running and `DATABASE_URL` is correct, then restart the server.
- Recaps also need a recognized face, so one person's history is not read to another.

</details>

<details>
<summary><b>The servos do not move</b></summary>

- Check the U2D2 adapter, servo power and the IDs (1 = tilt, 2 = pan).
- `ESP_ERR_INVALID_STATE` during startup can appear while the USB hub is still starting; the firmware retries.

</details>

<details>
<summary><b>The Windows build fails</b></summary>

- Move the project to a shorter path, then run `idf.py fullclean` and build again.
- `build-idf.bat build` sets the UTF-8 options needed on some systems.
- `build.ps1` contains paths for one developer's PC. Edit `$IdfPython` and `$BuildDir` before using it.

</details>

---

## Security and privacy

- **Use a trusted network only.** Most robot and server endpoints have no authentication. Do not expose ports 80 or 8000 to the internet.
- **Never commit secrets.** `server/.env` is ignored by Git, but `server/server_config.json` is not, so do not store keys in it.
- **Treat face data as personal data.** Get consent before registering anyone. Face samples and logs stay in `server/data/`, which Git ignores apart from the models and the example file.
- **Know what leaves your network.** ElevenLabs receives audio or reply text, and AWS Rekognition receives camera images, when those services are enabled.
- **Change the default setup password.** The setup access point uses a fixed password in [`main/wifi_config.h`](main/wifi_config.h).
- **Use a strong database password** instead of the sample one in `.env.example`.

> [!IMPORTANT]
> NiNO is a prototype, not a medical device. Do not rely on it as the only reminder for medication.

---

## Documentation

| Topic | Guide |
| --- | --- |
| **Overview** | [Firmware flow](docs/FIRMWARE_FLOW.md) · [Server flow](docs/SERVER_FLOW.md) · [Voice query flow](docs/VOICE_QUERY_FLOW.md) |
| **Architecture** | [Firmware](docs/FIRMWARE_ARCHITECTURE.md) · [Server](docs/SERVER_ARCHITECTURE.md) |
| **Server setup** | [Server guide](server/README.md) · [Database](docs/DBP.md) · [Emotion integration](docs/SERVER_INTEGRATION.md) |
| **Connectivity** | [Wi-Fi provisioning](docs/WIFI_PROVISION.md) · [mDNS](docs/MDns.md) · [Mobile app](docs/MOBILE-APP%20COM.md) · [Multiple robots](docs/multires.md) |
| **Features** | [Alarms](docs/ALARM.md) · [Voice face registration](docs/VOICE_FACE_REGISTRATION.md) · [Eye states](docs/Eye%20states.md) |
| **Motion** | [Servos](docs/SERVO.md) · [Face tracking](docs/Track.md) · [Record and play](docs/rec%26play.md) |
| **Audio** | [USB 4-mic](docs/USB-4MIC-INTEGRATION.md) · [Audio streaming](docs/AUDIO_STREAMING_FLOW.md) |

Some design notes in `docs/` describe earlier versions, including the old "Hi ESP" wake word. Where they differ, follow this README and the source code.
