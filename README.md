# ai-home-assistant

**Piper** — an AI home assistant *with a body*: it **hears** (INMP441 mic → Whisper
STT), **thinks** (Ollama LLM), **speaks** (Piper neural TTS streamed to the board),
**sees** (ESP32-CAM + moondream VLM) and **senses** the room (BME280 / PIR / light
over MQTT). Sarcastic personality, autonomous sensor/vision commentary, and a little
OLED face with buttons.

## Layout
- **`robot-brain/`** — the Python brain on the Raspberry Pi:
  - `brain.py` — MQTT + HTTP `:8080`: `/stt` (faster-whisper), LLM reply, Piper TTS,
    streams audio to the board; wake-word "Piper"; "look / what do you see" via the
    camera VLM; live conversation mirrored to the OLED.
  - `commentator.py` — 30-min sensor report + suggestions, occasional quips,
    PIR/camera (frame-diff) reactions (throttled), all sarcastic.
  - `caption.py` — camera → OLED captioner.
  - `cam_tracker.py` — person tracker: VLM locates a person in the live frame and
    drives the pan (D18) / tilt (D23) camera head on esp32-02 via
    `tsn/cmd/esp32-02/servo {"deg":..,"tilt":..}`; parks home when empty.
  - `esp_keeper.py` — releases DTR/RTS on the CH340 boards (skips the FTDI camera).
- **`esp32-cam/`** — ESP32-CAM firmware serving `/stream` (MJPEG) and `/jpg` — the
  assistant's eyes. Uses `shared/` for WiFi provisioning.
- **`shared/`** — vendored shared ESP-IDF components (provisioning/OTA/version).
- **`docs/boards.md`** — board/MAC map.

## Device firmware note
The main **sensor + voice board (esp32-01)** runs the **esp32-agent** firmware from the
TSN/infra repo, built as `-DHTSN_DEVICE_ID=esp32-01`. This repo owns the **AI** (Python)
and the **camera** firmware; boards talk to the brain over MQTT/HTTP.

## Setup
```
git clone https://github.com/SMK-Services/ai-home-assistant.git
pip install faster-whisper piper-tts requests paho-mqtt pillow
# env: MQTT_HOST/USER/PASS, DEVICE_ID=esp32-01, OLLAMA_URL, LLM_MODEL,
#      WHISPER_MODEL, PIPER_BIN, PIPER_MODEL, CAM_URL, TRACKER_CAM_URL,
#      VLM_MODEL, VLM_URL
# camera: cd esp32-cam && idf.py build
```
