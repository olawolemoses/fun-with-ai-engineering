# 🚀 DriveAudit AI
### *Automated Marketing Compliance & SEO at Scale*

**DriveAudit AI** is a high-speed intelligence tool built for marketing teams to audit entire Google Drive folders in seconds. Using **Gemini 1.5 Flash**, it automatically generates SEO-friendly alt-text, detects brand-safety violations, and extracts dominant color palettes—writing everything directly back to a **Google Sheet**.

---

## 📋 The Problem
Marketers and SEO managers spend hours manually writing alt-text for accessibility and checking if assets match brand guidelines. 
* **Manual entry is slow.**
* **Accessibility (ADA compliance) is often ignored.**
* **Brand consistency (colors/safety) is hard to track at scale.**

## ✅ The Solution
**DriveAudit AI** connects directly to your Google ecosystem. No downloading, no re-uploading. 
1. **Connect:** Authenticate with Google Drive via OAuth2.
2. **Select:** Pick a folder of marketing images using the Google Picker.
3. **Audit:** Gemini 1.5 Flash "sees" the images and analyzes them for context.
4. **Report:** A Google Sheet is automatically generated in the same folder with all metadata.

---

## 🛠️ Tech Stack
* **Backend:** [FastAPI](https://fastapi.tiangolo.com/) (Asynchronous Python)
* **AI Engine:** [Google Gemini 1.5 Flash](https://ai.google.dev/) (Multimodal Vision)
* **Storage/Auth:** [Google Drive API](https://developers.google.com/drive) & [OAuth2](https://developers.google.com/identity/protocols/oauth2)
* **Data Export:** [Google Sheets API](https://developers.google.com/sheets)
* **Frontend:** [Vue.js](https://vuejs.org/) + [Google Picker API](https://developers.google.com/picker)

---

## 🚀 2-Day Sprint Features
- [x] **Google OAuth2 Integration:** Secure "Sign in with Google."
- [x] **Multimodal Analysis:** Single-pass AI processing for Alt-text, Safety, and Colors.
- [x] **Batch Processing:** Handles multiple images simultaneously using Python `asyncio`.
- [x] **Sheet Auto-Generation:** Creates a formatted report in the user's Drive folder.

---

## 🛠️ Installation & Setup

### 1. Clone the Repo
```bash
git clone [https://github.com/olawolemoses/fun-with-ai-engineering.git](https://github.com/olawolemoses/fun-with-ai-engineering.git)
cd driveaudit-ai