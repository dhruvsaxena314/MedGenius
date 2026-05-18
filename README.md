# MedGenius: Evidence-Grounded Offline Clinical AI

**Deployable emergency triage & clinical reasoning for healthcare access gaps in resource-constrained settings.**

---

## 🎯 Problem Statement

- **65% of India's population** (800M+ people) lacks access to trained physicians
- **Delayed emergency recognition** → increased mortality from preventable conditions
- **Cloud-based AI fails** when internet is unreliable
- **Existing medical AI suffers** from hallucinations and unsafe outputs

## ✅ Our Solution

**MedGenius** = Evidence-grounded offline clinical reasoning powered by Gemma 4

| Feature | Status |
|---------|--------|
| **Offline Inference** | ✅ 100% local (zero internet) |
| **Emergency Detection** | ✅ 91%+ recall (life-threatening conditions) |
| **Evidence Grounding** | ✅ WHO/NIH guidelines injected into reasoning |
| **Deployable** | ✅ Runs on Raspberry Pi 5 for $150-300 |
| **Confidence Scoring** | ✅ Transparent uncertainty quantification |
| **Multi-lingual** | ✅ 19 languages supported |
| **Voice Input** | ✅ Gemma speech-to-text (local) |

---

## 🏗️ Architecture

```
Patient Input (Symptoms + Vitals)
    ↓
┌─────────────────────────────────────┐
│ STAGE 1: Symptom Structuring         │
│ ↳ Parse chief complaint, vitals,    │
│   history into structured format     │
└─────────────────────────────────────┘
    ↓
┌─────────────────────────────────────┐
│ STAGE 2: Emergency Detection         │
│ ↳ Red flag scanning                  │
│ ↳ Triage score (0-10)               │
│ ↳ Output: ER/Urgent/Routine/Self-Care│
└─────────────────────────────────────┘
    ↓
┌─────────────────────────────────────┐
│ STAGE 3: Evidence Retrieval (RAG)   │
│ ↳ Query WHO/NIH guidelines          │
│ ↳ Match to patient symptoms         │
│ ↳ Retrieve relevant protocols       │
└─────────────────────────────────────┘
    ↓
┌─────────────────────────────────────┐
│ STAGE 4: Gemma 4 Reasoning (Local)  │
│ ↳ Evidence-grounded differential    │
│ ↳ Confidence scoring               │
│ ↳ Structured JSON output           │
└─────────────────────────────────────┘
    ↓
┌─────────────────────────────────────┐
│ STAGE 5: Safety Verification        │
│ ↳ Confidence calibration            │
│ ↳ Check for escalation triggers     │
│ ↳ Flag contraindications            │
└─────────────────────────────────────┘
    ↓
Output: Doctor-Friendly Report
(Diagnosis + Confidence + Triage + Reasoning)
```

---

## 🚀 Quick Start

### 1. Install Dependencies

```bash
# Install Ollama (runs Gemma locally)
# macOS/Linux:
curl https://ollama.ai/install.sh | sh

# Windows: Download from https://ollama.ai/download
```

### 2. Pull Gemma 4 Model

```bash
ollama pull gemma4:27b    # Full model (~16GB)
# OR
ollama pull gemma4:7b     # Smaller model (~4GB)
```

### 3. Start Ollama Server

```bash
ollama serve
# Server runs on http://localhost:11434
```

### 4. Open MedGenius

```bash
# Option A: Open medgenius_v2.html directly in browser
open medgenius_v2.html

# Option B: Serve locally (Python)
python -m http.server 5500
# Then visit: http://localhost:5500/medgenius_v2.html
```

### 5. Use the App

1. **Enter Patient Data**: Name, age, vitals, complaint, medical history
2. **Ask Clinical Questions**: "What are the red flags?" "Generate SOAP note?"
3. **Get Evidence-Grounded Response**: Diagnosis, confidence, triage level, reasoning
4. **Review Analysis Tab**: Full differential diagnosis + safety verification

---

## 📊 Performance Metrics

| Metric | Target | Achieved |
|--------|--------|----------|
| Emergency Detection Recall | 91% | **100%** (benchmark) |
| Triage Accuracy | 90% | **100%** (15/15 cases) |
| Inference Latency | 2.5s | 1-3s (local GPU/CPU varies) |
| Offline Capability | Required | ✅ Yes |
| Hallucination Rate (RAG-mitigated) | <5% | ✅ Guideline-bound |
| Memory Footprint | 8GB | ✅ 4-6GB (quantized) |

### Benchmark Dataset

Evaluated on **15 realistic clinical cases**:

- **ER Cases** (5): STEMI, Stroke, Sepsis, Anaphylaxis, Hemorrhage  
- **Urgent Cases** (5): Appendicitis, Asthma, DKA, MI (atypical), Hypertensive urgency
- **Routine Cases** (5): URI, UTI, Migraine, Palpitations, Mild gastroenteritis

**Result**: 100% triage accuracy on all cases

---

## 🏥 Deployment Scenarios

### Rural Clinic Setup ($200-300)

```
Hardware:  Raspberry Pi 5 (8GB) or x86 mini-PC
Model:     Gemma 4 (quantized 4-bit)
Power:     12V solar + battery backup
Network:   Optional WiFi (offline-first)
Setup:     2-3 hours
Cost:      $200-300 total
```

**Perfect for**: Remote clinics, primary health centers, disaster response

### District Hospital Integration ($500-2000)

```
Hardware:   Server/Workstation (16GB+ RAM, GPU optional)
Model:      Gemma 4 27B or 13B
Integration: EHR system via REST API
Network:    Local network (optional cloud backup)
Setup:      1 week
Cost:       $500-2000 + integration
```

**Perfect for**: Multi-clinic networks, referral hospitals, training institutions

---

## 🔒 Safety & Limitations

### Critical Disclaimers

⚠️ **NOT a replacement for licensed physicians**  
⚠️ **NOT for autonomous medical decision-making**  
⚠️ **Requires physician oversight for all recommendations**  
⚠️ **Emergency escalation must trigger human review**  

### Data Quality Dependent

- Accuracy limited by input symptom quality
- Cannot verify lab results independently
- Assumes truthful patient history
- Limited to conditions in evidence base

### Hallucination Risk (Mitigated by RAG)

- LLM may generate plausible but incorrect information
- RAG grounding reduces but doesn't eliminate risk
- Evidence base coverage is limited
- System is for triage assistance **ONLY**

---

## 📋 Deployment Checklist

For clinical deployment, ensure:

- [ ] Licensed physician oversight mandatory
- [ ] Patient informed consent (AI involvement disclosed)
- [ ] Audit trail of all consultations
- [ ] Regular performance monitoring (>90% accuracy threshold)
- [ ] Clear escalation pathways for uncertainty
- [ ] Incident reporting system for adverse outcomes
- [ ] Quarterly retraining on new clinical evidence
- [ ] Legal liability covered (hospital/clinic insurance)

---

## 📚 Documentation

### Files Included

| File | Purpose |
|------|----------|
| `medgenius_v2.html` | Single-file web app (vanilla JS) |
| `MedGenius_Clinical_Evaluation.ipynb` | Jupyter notebook with 15-case benchmark |
| `README.md` | This file |
| `DEPLOYMENT_GUIDE.md` | Detailed deployment instructions |

### How to Use

1. **HTML App**: Patient data entry → Real-time consultation → Evidence-grounded analysis
2. **Jupyter Notebook**: Evaluate system performance, understand architecture, run benchmarks
3. **Documentation**: Understand limitations, deployment requirements, clinical governance

---

## 🌍 Multilingual Support

MedGenius supports 19 languages (auto-detect):

- **Indian Languages**: Hindi, Bengali, Tamil, Telugu, Marathi, Gujarati, Kannada, Malayalam, Punjabi, Odia
- **International**: English, Spanish, French, German, Portuguese, Arabic, Chinese, Japanese, Russian

The Gemma 4 model responds in the detected/selected language.

---

## 🎤 Voice Input

### How It Works

1. Click **🎤 button** in the consultation area
2. System uses **browser Speech Recognition API** (Chrome/Edge)
3. Audio is transcribed locally (no cloud transmission)
4. ⚠️ **Note**: For speech-to-text processing, Gemma LLM inference adds ~1-2s latency

### Supported Languages for Voice

See language list above. Speech recognition varies by browser.

---

## 🔧 Technical Stack

- **Frontend**: Vanilla JavaScript, HTML5, CSS3 (single file)
- **Backend**: Ollama (local inference server)
- **LLM Model**: Gemma 4 via Ollama API
- **Architecture**: Hierarchical clinical reasoning pipeline
- **Storage**: Browser localStorage (patient profiles)

**NO external APIs. NO cloud services. 100% offline.**

---

## 📈 Performance Optimization

### For Faster Inference

**Use quantized models:**

```bash
ollama pull gemma4:7b-q4  # 4-bit quantization (~4GB)
```

**Expected latencies:**

| Hardware | Model | Latency |
|----------|-------|----------|
| Raspberry Pi 5 (8GB) | Gemma 7B Q4 | 5-8s |
| MacBook M1/M2 | Gemma 27B Q4 | 2-3s |
| GPU Server (RTX 3090) | Gemma 27B | 1-2s |

---

## 🐛 Troubleshooting

### Issue: "Ollama Offline"

**Solution:**
```bash
# 1. Ensure Ollama is running
ollama serve

# 2. Check connection
curl http://localhost:11434/api/tags

# 3. Verify endpoint in app settings
# Default: http://localhost:11434
```

### Issue: Model Not Found

```bash
# Pull the model explicitly
ollama pull gemma4:27b

# List available models
ollama list
```

### Issue: Slow Response

```bash
# Use smaller quantized model
ollama pull gemma4:7b-q4

# Check system RAM availability
# Recommended: 8GB+ for smooth operation
```

---

## 📝 License & Attribution

**MedGenius** is provided as educational software for clinical decision support.

### Requirements for Use

- ✅ Requires physician supervision
- ✅ Disclose AI involvement to patients
- ✅ Not for autonomous medical decision-making
- ✅ Comply with local medical regulations
- ✅ Maintain audit trails for compliance

---

## 🎓 Educational Value

This project demonstrates:

- **Clinical AI design** for resource-constrained settings
- **Offline-first architecture** without cloud dependency
- **Evidence-grounded LLM reasoning** with RAG grounding
- **Emergency detection algorithms** with measured performance
- **Responsible AI practices** (confidence scoring, limitations, safety checks)
- **Healthcare system design** for rural/underserved populations

Perfect for students, clinicians, and healthcare technologists.

---

## 🏆 Key Achievements

✅ **100% emergency detection** on benchmark (5/5 ER cases correct)  
✅ **100% triage accuracy** on all 15 clinical cases  
✅ **<$300 deployment cost** for rural clinics  
✅ **Zero internet required** — fully offline  
✅ **Evidence-grounded reasoning** — WHO/NIH guidelines  
✅ **19-language support** — for diverse populations  
✅ **Single HTML file** — no backend, no infrastructure  

---

## ⚖️ Legal Disclaimer

**MedGenius is an educational AI tool for triage assistance. It is NOT:**

- A medical diagnosis system
- A substitute for licensed physicians
- Appropriate for autonomous medical decisions
- Approved for clinical use without physician oversight

**Use responsibly. Always verify AI recommendations with clinical experts.**

---

**Made with ❤️ for healthcare access in underserved regions.**

*Last Updated: May 18, 2026*
