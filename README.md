# 🎓 Scholarship Guidance Platform (SGP)

A **privacy-focused, pre-submission scholarship readiness platform** that helps
students find and fix preventable application and document errors **before**
submitting on official portals such as NSP and UMIS.

> Built as my first mini project during my internship at **Cybernaut Edu-Tech LLP**.

---

## 📌 Problem Statement
Students often lose scholarships because of avoidable mistakes: name or DOB
mismatches across documents, wrong document types, expired certificates, or
bank accounts not DBT-ready. SGP checks these issues in advance and tells the
student exactly what to correct.

> **Note:** SGP is a pre-submission readiness checker. It does **not** replace
> NSP/UMIS, authenticate government records, or guarantee scholarship approval.
> The official portal remains the source of truth.

## ✨ Features
- 📄 **Document verification:** OCR on 10 document types (Aadhaar, Class 10/12
  marksheets, income and community certificates, bank passbook, bonafide, etc.)
- 🔍 **Cross-document consistency checks:** name, DOB, category, institution,
  course and IFSC validation
- ✅ **Eligibility engine:** multi-criteria matching across 25 government
  schemes (Tamil Nadu and Central/NSP)
- 📊 **Readiness Score (100 points):** transparent breakdown with the exact
  reason for every deduction
- 🤖 **AI scholarship chatbot:** NLP-based Q&A with a built-in knowledge base
- 🏦 **DBT guidance:** Aadhaar-seeding and DBT-readiness help
- 🔔 **Renewal alerts:** plan scholarship renewals ahead of time
- 📝 **Reports:** review and report issues
- 🌐 **6 languages:** English, Hindi, Tamil, Malayalam, Kannada, Telugu
- 🔒 **Privacy-first:** OCR runs in the browser; only non-sensitive summaries
  reach the AI service

## 🛠️ Tech Stack
| Layer | Technology |
|---|---|
| Frontend | React 19, React Router, Vanilla CSS |
| OCR & PDF | Tesseract.js, PDF.js |
| Backend | Node.js, Express |
| Security | reCAPTCHA Enterprise, session tokens, rate limiting, CORS |
| Testing | Jest, React Testing Library |

## 📂 Project Structure
```
scholarship-guidance-platform/
├── public/                 # Static assets, OCR (tesseract) & PDF.js workers
├── src/
│   ├── components/         # Dashboard, DocumentUpload, Eligibility, Chat, etc.
│   ├── engine/             # Eligibility, search & NSP readiness engines
│   ├── knowledge/          # Scholarship schemes & Q&A knowledge base
│   ├── utils/              # OCR parsing, verification, document classifier
│   └── adapters/           # Profile/taxonomy adapter
├── scholarship-backend/    # Express secure backend
└── scripts/
```

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ and npm

### Frontend
```bash
git clone https://github.com/<your-username>/scholarship-guidance-platform.git
cd scholarship-guidance-platform
npm install
npm start
```
Open http://localhost:3000

### Backend
```bash
cd scholarship-backend
npm install
cp .env.example .env     # add your own keys
npm start
```

### Run Tests
```bash
npm test
```

## 🧠 What I Learned
- Building an OCR pipeline and parsing noisy text into structured fields
- Designing rule-based eligibility logic that never hard-rejects unverified rules
- Securing a backend with rate limiting, CAPTCHA and session tokens
- Writing unit and regression tests for engines and parsers
- Privacy-first design and honest product boundaries

## 🔮 Future Scope
- Official NSP/DigiLocker integration (where authorised access is available)
- Persistent email/SMS renewal reminders
- Mobile app version
- More states and schemes

## 🙏 Acknowledgements
Thanks to **Cybernaut Edu-Tech LLP** and my mentors for their guidance.
