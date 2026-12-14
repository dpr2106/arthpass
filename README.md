# ArthPass — On-Device Credit Passport for India's Gig Workforce

> **Track:** FinTech and Commerce | **iQOO Builders Cup 2026**

## 1. The Problem
Over **400M+ gig workers, delivery partners, and micro-merchants** in India are "credit invisible"—rejected by formal banks or pushed to predatory loan apps because they lack a traditional CIBIL score. Yet their smartphones already hold years of UPI/bank/utility SMSes and paper supplier bills proving steady cashflow. Existing fintech apps require uploading sensitive financial SMS logs to cloud servers, creating major privacy and trust barriers.

## 2. Solution Overview
**ArthPass** is a privacy-first, offline-first **Kotlin Android** app that converts a user's local transactional SMS history and scanned paper bills into a verifiable **Credit Readiness Score (0–100)** with explainable improvement tips—**with zero raw financial data ever leaving the phone**.

- **Zero Bank Login:** Never asks for netbanking credentials or UPI PINs.
- **Zero Cloud Upload:** All parsing, feature engineering, and ML scoring run locally on-device.
- **Zero-Leak Sharing:** Exports only a cryptographically signed Credit Summary (no raw SMSes).

## 3. Phone-Central Architecture (On-Device AI + Camera)

```text
[Bank/UPI SMSes] ──(Read-Only, DLT Filtered)──┐
                                              ├──▶ [Local Feature Engine] ──▶ [LiteRT (.tflite) Model]
[Paper Bills] ────(CameraX + ML Kit OCR)──────┘                                        │
                                                                                       ▼
[Signed Credit Passport PDF/JSON] ◀──(Android Keystore)── [Encrypted Room DB + Score (0–100)]
```

### Core Components
1. **On-Device SMS Cashflow Parser (`ContentResolver` + Hybrid NLP):**
   - Filters strictly by verified Indian bank/UPI **DLT sender headers** (ignores personal chats & OTPs).
   - Uses deterministic bank templates + lightweight on-device NER fallback to extract inflows, outflows, and `"Avl Bal"` continuity checks.
2. **CameraX + ML Kit OCR (`CameraX` + `TextRecognition`):**
   - Scans physical supplier bills, utility receipts, and cash logs so offline cashflow is captured.
3. **On-Device ML Scoring (`LiteRT` / TensorFlow Lite):**
   - Computes behavioral features (income stability, expense-to-income ratio, minimum balance buffer, bill regularity) and runs a quantized tabular ML model locally in milliseconds.
4. **Tamper-Resistant Storage & Export:**
   - Stored in an encrypted local `Room` database; exported summaries are signed via **Android Keystore**.

## 4. Tech Stack
- **Mobile:** Kotlin, Jetpack Compose (Material 3), Coroutines/Flow, Clean Architecture
- **On-Device AI / CV:** LiteRT (TensorFlow Lite), ML Kit Text Recognition, CameraX
- **Storage & Security:** Room DB, Android Keystore, DLT Sender Verification

## 5. Prototype Roadmap (Dec 16–20)
- **Day 1:** Train & quantize `.tflite` credit-readiness model in Python on calibrated gig-worker cashflow features.
- **Day 2:** Kotlin Clean Architecture, `Room` DB, DLT-filtered SMS parser + Demo Mode sample pack.
- **Day 3:** `CameraX` + `ML Kit` bill scanner + `LiteRT` Kotlin inference integration.
- **Day 4:** Jetpack Compose dashboard (Score gauge, cashflow trends, "What-If" tips, signed export) + demo video.
