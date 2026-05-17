# MedGenius# MedGenius — AI Clinical Ecosystem

> **Gemma 4 Good Hackathon Submission**
> A complete, offline-capable clinical intelligence system built for the 1.8 billion people without reliable access to healthcare.

---

## What is MedGenius?

MedGenius is not a symptom checker. It is a full clinical decision support ecosystem — covering the entire patient journey from first complaint through diagnosis, lab analysis, risk stratification, SOAP documentation, and follow-up planning. It runs entirely on a local Gemma 4 model via Ollama. No internet. No cloud API. No data leaves the device.

Built for community health workers, rural clinics, and tribal health camps where a doctor may be 40 km away and the patient speaks Odia, not English.

---

## Features

- **19-language support** — auto-detects script at character level, responds natively in Hindi, Odia, Tamil, Bengali, Arabic, Chinese, Japanese, and 12 more
- **Multimodal image analysis** — attach X-rays, ECGs, skin photos, wound images; analyzed in full patient context
- **Deep patient context engine** — vitals, PMH, medications, allergies, social history, physical exam, symptom timeline all fed to every query
- **Real-time emergency alarm** — audible alarm + pulsing overlay fires on ER triage or ≥88% confidence on 30+ life-threatening conditions
- **Post-diagnosis lab analysis** — enter lab values after diagnosis; AI interprets them against the full clinical picture
- **Drug interaction checker** — cross-references all suggested treatments against patient's medication list and allergy profile
- **SOAP note generation** — auto-generated at every consultation stage, exportable as plain text
- **Risk stratification** — cardiovascular risk, 30-day mortality, hospital admission likelihood
- **ICD-10 mapping** — every diagnosis mapped to standard codes automatically
- **Voice input** — continuous multilingual speech recognition via Web Speech API
- **Patient registry** — PID-based patient dictionary with full profile save/load
- **ELI5 mode** — translates clinical output into plain language for patients and families
- **Full Gemma 4 model family** — works across gemma4:e2b (4GB RAM, no GPU) to gemma4:31b

---

## Setup — 5 Steps

### Prerequisites
- [Ollama](https://ollama.com) installed on your machine
- A modern browser (Chrome or Edge recommended for voice input)
- Minimum 4GB RAM for gemma4:e2b; 16GB+ for gemma4:27b

### Step 1 — Install Ollama

```bash
# macOS / Linux
curl -fsSL https://ollama.com/install.sh | sh

# Windows
# Download installer from https://ollama.com/download
```

### Step 2 — Pull a Gemma 4 model

```bash
# Lightweight — runs on 4GB RAM, no GPU (recommended for low-spec hardware)
ollama pull gemma4:e2b

# Balanced — best for most clinical use cases
ollama pull gemma4:12b

# Full power — clinic-grade reasoning (requires 16GB+ RAM)
ollama pull gemma4:27b
```

### Step 3 — Start Ollama server

```bash
ollama serve
```

Keep this terminal open. Ollama listens on `http://localhost:11434` by default.

### Step 4 — Open MedGenius

Download `medgenius.html` and open it in Chrome or Edge. No installation. No build step. Just open.

### Step 5 — Configure the model

On the **Patient** page, scroll to **Ollama Config** in the left sidebar. Set the endpoint to `http://localhost:11434` and select your pulled model from the dropdown. The status indicator in the top-right will turn green when connected.

You are ready.

---

## Usage Guide

### Patient Page
Fill in demographics, vitals, chief complaint, physical exam findings, medications, allergies, and social history before starting a consultation. The more context you provide, the more accurate the AI's reasoning. Use the symptom timeline to log the progression of the patient's condition.

### Consult Page
Type your clinical query in any language — the AI auto-detects and responds in the same language. Use the quick-action chips for common queries (red flags, SOAP note, drug check, ICD-10, triage). Attach images using the upload zone. Use the voice button for hands-free input. Hit **SOAP** to generate a note instantly or **ELI5** to get a plain-language explanation.

### Analysis Page
After a consultation, click **Run Deep Clinical Analysis** for a comprehensive structured report — differential diagnoses with confidence scores, stepwise treatment plan, SOAP note, medication safety check, risk stratification, lab interpretation, and follow-up schedule. Enter lab values in the Lab Interpretation panel for AI-powered result analysis in full patient context.

### Emergency Alarm
If the AI assigns ER triage or identifies a life-threatening condition with ≥88% confidence, an audible alarm fires automatically with a pulsing overlay instructing the user to call emergency services. Dismiss only after the situation is acknowledged.

---

## Model Selection Guide

| Model | RAM Required | GPU | Best For |
|---|---|---|---|
| gemma4:e2b | 4GB | Not required | Rural health camps, low-spec laptops |
| gemma4:e4b | 6GB | Not required | Community clinics, slightly better reasoning |
| gemma4:12b | 8GB | Optional | General clinic use, strong reasoning |
| gemma4:27b | 16GB | Recommended | Full clinical accuracy, recommended default |
| gemma4:31b | 20GB+ | Required | Maximum accuracy, hospital/research setting |

---

## Tech Stack

| Layer | Technology |
|---|---|
| AI Model | Gemma 4 (e2b / e4b / 12b / 27b / 31b) |
| Local Inference | Ollama streaming chat API |
| Frontend | Vanilla HTML + CSS + JavaScript (single file) |
| Storage | Browser localStorage (fully local, zero egress) |
| Voice Input | Web Speech API |
| Emergency Audio | Web Audio API |
| Image Handling | FileReader API + base64 encoding |
| Fonts | Google Fonts via CDN (Lora, Nunito, JetBrains Mono) |
| Dependencies | Zero npm packages, zero build step |

---

## Project Structure

```
medgenius/
├── medgenius.html        # Complete application — primary deliverable
├── README.md             # This file
├── DEMO.md               # Scripted demo walkthrough
└── screenshots/
    ├── patient-page.png
    ├── consult-response.png
    ├── analysis-page.png
    └── emergency-alarm.png
```

---

## Limitations

MedGenius is an educational and decision-support tool. It has not undergone clinical validation trials. It is not a substitute for professional medical judgment. Emergency alarm thresholds are conservative by design but may produce false positives. Voice input accuracy depends on browser implementation and background noise. Always verify AI recommendations with a licensed physician before acting.

---

## Real-World Impact Target

**Primary users:** ASHA workers, community health volunteers, rural clinic staff, tribal health camp operators across India and similar low-infrastructure regions.

**Target population:** The 1.8 billion people globally without reliable access to clinical diagnostic support — specifically districts like Sundargarh, Keonjhar, and Malkangiri in Odisha where specialist doctors are scarce and patients speak tribal languages or Odia.

**SDG Alignment:** SDG 3 — Good Health and Well-Being. Specifically targets universal health coverage and access to quality essential healthcare services.

---

## Future Roadmap

- Fine-tuning Gemma 4 on anonymised Indian clinical case data
- Offline-packaged Electron app for zero-browser-dependency deployment
- ASHA worker pilot in Sundargarh district, Odisha
- SMS-mode output for 2G feature-phone environments
- Integration with India's Ayushman Bharat Digital Health Mission (ABDM) patient ID system
- Quantised model benchmarks for Raspberry Pi deployment

---

## Disclaimer

MedGenius is built for educational purposes and clinical decision support only. It is not a licensed medical device. All AI outputs must be reviewed by a qualified healthcare professional before being acted upon. Emergency alarm activation does not replace calling emergency services — it prompts the operator to do so immediately.

---

*Built for the Gemma 4 Good Hackathon · May 2026*
*A project from Odisha, India — for the world.*
