# ShrutAI

A hackathon prototype of a driver voice assistant: speech is transcribed, the caller is matched to a driver record when possible, and a language-matching reply is generated, with a keyword check that flags a warm handoff to a human agent.

The default branch (`main`) currently holds only the project skeleton. The voice API, wake-word listener, and noise-filter experiments live on separate branches, documented below.

![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-audio_experiments-3776AB?logo=python&logoColor=white)

## Overview

ShrutAI is aimed at drivers who call in about battery swaps, payments, and subscriptions. The intended flow is: capture speech, clean or detect it, transcribe it, look up the driver, and answer in the language the driver used. If the reply indicates a transfer, the API sets a handoff flag.

What this repository actually contains is split across branches:

- **`main`:** an Express health-check server, an empty `ml/noise_filter/app.py`, and a `client` gitlink whose commit is not available.
- **`feature/audio-processing`:** the voice HTTP API, Groq transcription and chat, driver and swap-log models, and an Excel import script.
- **`feat/wake-word-iphone`:** a local Whisper listener that watches the microphone for the wake word.
- **`Noise_mb`:** offline scripts that record microphone audio and denoise WAV files.

There is no working React client in this repository, and the pieces on the feature branches are not wired into one runnable app on `main`.

## Features

These behaviors are implemented on the named branches. They are not present on `main`.

### Voice API (`feature/audio-processing`)

- `POST /api/voice/talk` accepts either an uploaded `audio` file or a `text` field, plus an optional `mobileNumber`.
- If audio is uploaded, the file is transcribed with Groq Whisper Large v3 using language hint `hi`, then deleted from the temporary upload folder.
- The caller is looked up in MongoDB by phone number. If that fails, the transcript is scanned for a driver ID matching `D` followed by 4 to 7 digits. A match can append the current phone number to that driver's `mobileNumbers` list.
- Known drivers contribute name, driver ID, subscription status, last swap time, and the first stored recent issue as context for the model. Unknown callers get instructions to ask for a driver ID or to register at a station.
- Groq `llama-3.3-70b-versatile` is prompted to act as a multilingual driver assistant, match Hindi, English, or Hinglish, keep replies short enough to hear while driving, and discuss payments, battery swaps, and subscriptions.
- The JSON response includes `transcript`, `reply`, `driverName`, and `handoffTriggered`. The handoff flag is true when the model reply contains phrases such as "human agent", "connecting you", "transferring", or "agent se connect".
- `server/importData.js` wipes and reloads the `drivers` and `swaplogs` collections from the Excel files in `server/data/`.

### Wake-word listener (`feat/wake-word-iphone`)

- `shrutai_listen.py` records 16 kHz mono audio, skips quiet chunks below an RMS threshold, transcribes about two seconds of speech with OpenAI Whisper `base` in English, and prints a detection when the transcript contains one of several spellings of "ShrutAI".
- On detection it runs the macOS `say` command. It does not call the voice API.
- `test_mic.py` lists input devices so the iPhone microphone index can be noted. The listener currently opens device index `0`.

### Noise filter (`Noise_mb`)

- `live_mic_test.py` records 10 seconds of 16 kHz mono audio to `raw_mic_output.wav`.
- `rnn_processor.py` denoises a WAV file with RNNoise and writes an amplified 16-bit WAV.
- `debug_rnn.py` and `test_audio.py` print audio stats for the same pipeline.
- `app.py` defines a 300-3400 Hz bandpass helper. The load, denoise, and save steps in that file are commented out.

## How it works

### Branch layout

```mermaid
flowchart TB
    subgraph mainBranch["main"]
        Health["Express GET /health"]
        EmptyML["ml/noise_filter/app.py empty"]
        ClientLink["client gitlink, commit missing"]
    end
    subgraph voiceBranch["feature/audio-processing"]
        Talk["POST /api/voice/talk"]
        STT["Groq Whisper Large v3"]
        ID["Driver lookup by phone or spoken ID"]
        LLM["Groq Llama 3.3 70B"]
        DB[("MongoDB drivers and swap logs")]
        Talk --> STT --> ID --> LLM
        ID --> DB
    end
    subgraph wakeBranch["feat/wake-word-iphone"]
        Mic["Microphone"] --> Whisper["Whisper base"] --> Wake["Wake-word match"]
    end
    subgraph noiseBranch["Noise_mb"]
        Rec["Mic recording"] --> RNN["RNNoise denoise"]
    end
```

The wake-word and noise-filter scripts are standalone. Nothing in the repository calls them from the Express server.

### Voice request flow

On `feature/audio-processing`, `server/index.js` loads environment variables and starts the Express app from `server/app.js` on port 5000. The only mounted route prefix is `/api/voice`.

1. Multer stores an optional `audio` upload under `uploads/`.
2. `transcribeAudio` sends the file to Groq, or the handler uses `req.body.text`.
3. `Driver.findOne({ mobileNumbers })` runs, then optionally `Driver.findOne({ driverId })`.
4. For a matched driver, the latest `SwapLog` for that `driverId` is loaded.
5. `getAIReply` sends the system prompt, a context message, and the transcript to Groq.
6. The handler returns JSON. It does not place a phone call or open an agent session.

`server/services/replyEngine.js` contains a few canned English replies and is not imported by the route.

### API endpoints

On `main`:

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| `GET` | `/health` | No | Returns `{ "status": "ShrutAI backend running" }`. |

On `feature/audio-processing`:

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| `POST` | `/api/voice/talk` | No | Transcribe or accept text, look up the driver, and return a model reply plus a handoff flag. Multipart field `audio`, or JSON/form fields `text` and `mobileNumber`. |

No authentication is implemented.

### Data model

Defined on `feature/audio-processing`:

| Collection | Fields in the schema | Notes |
| --- | --- | --- |
| `drivers` | `mobileNumbers[]`, `driverId`, `name`, `language`, `subscription.status`, `subscription.expiryDate`, `subscription.planType`, `lastSwap` | `driverId` is unique. `language` defaults to `Hinglish`. The voice route also reads `recentIssues[0]`, which is not declared on the schema. |
| `swaplogs` | `driverId`, `batteryId`, `swapTime`, `isMisplaced` | The voice route uses the newest log for the matched driver as "Last Swap". |

`server/importData.js` reads `data/CallRecording.xlsx` (`Date`, `Name`, `Issue type`, `Call recording link`, `Calling No.`) and `data/BatteryLogs.xlsx` (`batteryId`, `occupant`, `isMisplaced`, `createdAt`, `updatedAt`, `deletedAt`). Driver IDs are taken from battery-log `occupant` values that start with `D`, then assigned round-robin onto call-recording rows. Those spreadsheets contain caller names, phone numbers, and recording links.

## Project structure

On `main`:

```text
shrutai/
├── client                      Gitlink to commit 2492a47; no .gitmodules and the commit is missing
├── ml/noise_filter/app.py      Empty file
├── server/
│   ├── index.js                Express app with CORS, JSON parsing, and GET /health
│   ├── .env.example            Names of env vars used on the voice API branch
│   ├── package.json
│   └── package-lock.json
├── .gitignore
└── README.md
```

Additional files on other branches:

```text
feature/audio-processing
├── server/app.js
├── server/index.js
├── server/routes/voice.routes.js
├── server/services/aiService.js
├── server/services/replyEngine.js
├── server/models/Driver.js
├── server/models/SwapLog.js
├── server/importData.js
└── server/data/*.xlsx

feat/wake-word-iphone
├── shrutai_listen.py
├── test_mic.py
└── pyproject.toml

Noise_mb
└── ml/noise_filter/            Recording, RNNoise, and debug scripts plus sample audio
```

## Getting started

### Prerequisites

- Node.js 18 or later and npm, for the Express server
- Python 3.9 or later, for the wake-word and noise-filter branches
- A Groq API key and a MongoDB URI, for `feature/audio-processing`
- macOS, if you want the wake-word script's `say` confirmation

### Environment variables

`main` does not read environment variables. `server/.env.example` on `main` lists the names used by `feature/audio-processing`. After checking out that branch, create `server/.env` with those names.

| Name | Required on | Description |
| --- | --- | --- |
| `GROQ_API_KEY` | `feature/audio-processing` | Groq API key used for Whisper transcription and chat completions. |
| `MONGO_URI` | `feature/audio-processing` | MongoDB connection string used by `server/importData.js`. |

### Run the server on `main`

```bash
git clone https://github.com/coderadG/shrutai.git
cd shrutai/server
npm ci
npm start
```

Then open `http://localhost:5000/health`. The process listens on port 5000.

The `client` directory cannot be checked out: it is stored as a gitlink, `.gitmodules` is missing, and commit `2492a47cc452240df356bd90274cf364036a8254` is not on GitHub.

### Run the voice API branch

```bash
git clone https://github.com/coderadG/shrutai.git
cd shrutai
git checkout feature/audio-processing
cd server
npm install
# create .env with GROQ_API_KEY and MONGO_URI
npm start
```

`multer` is imported by the voice route and is not listed in that branch's `package.json`, so audio upload will fail until it is installed. The server also never calls `mongoose.connect`, so driver lookup cannot succeed until a database connection is added. `npm start` itself only loads the Express app.

To reload sample data after a database connection exists:

```bash
node importData.js
```

That script deletes existing driver and swap-log documents before inserting.

### Run the wake-word listener

```bash
git checkout feat/wake-word-iphone
python3 -m pip install openai-whisper pyaudio
python3 test_mic.py
python3 shrutai_listen.py
```

PyAudio needs PortAudio on the machine. The listener expects a working default input device.

### Run the noise-filter scripts

```bash
git checkout Noise_mb
cd ml/noise_filter
python3 -m pip install numpy soundfile scipy noisereduce pyaudio pyrnnoise
python3 live_mic_test.py
python3 rnn_processor.py
```

`app.py` on this branch does not process a file unless the commented pipeline is restored and an input path is set.

## Known limitations

- `main` is a health-check skeleton. The React client is not in the repository.
- Feature work is split across unmerged branches.
- The voice server does not connect to MongoDB, and `multer` is missing from `package.json`.
- `recentIssues` is used by the voice route and the import script but is not in `DriverSchema`.
- Warm handoff is a substring check on the model reply, not a transfer to a live agent.
- The wake-word script does not send audio to the voice API.
- `ml/noise_filter/app.py` on `main` is empty.
- Call-recording and battery-log spreadsheets on `feature/audio-processing` include personal contact data.

## Tech stack

- **On `main`:** Node.js, Express 5, CORS
- **On `feature/audio-processing`:** Express, Groq SDK, Mongoose, dotenv, xlsx, csv-parser
- **On `feat/wake-word-iphone`:** Python, openai-whisper, PyAudio, NumPy
- **On `Noise_mb`:** Python, NumPy, SoundFile, SciPy, noisereduce, PyAudio, RNNoise

The GitHub description calls this a MERN project. No React source is present in this repository.

## Author

Radhika Goel ([@coderadG](https://github.com/coderadG))
