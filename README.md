# OnushilanPay  
### "Discipline in Learning, Simplicity in Payments"  

OnushilanPay (short: **OnuPay**) is a **serverless education payment system** designed to solve one of Bangladesh’s biggest challenges:  
**parents still pay school/institute fees in cash**, often through children or relatives → leading to delays, misuse, or lost money.  

OnuPay enables parents to pay fees **directly to schools and madrasahs via mobile app**.  
Schools get **instant receipts, reconciliation, and AI-powered reminders** — all deployed securely on **Google Cloud Run**.  

---

## 🚨 Problem in Bangladesh  
- 70%+ schools still rely on **cash-based fee collection**.  
- Parents send money with children → often misused or lost.  
- No proper receipts or **digital reconciliation**.  
- Schools face accounting errors and **manual workload**.  

---

## 💡 Solution: OnushilanPay  
- Parents → Open OnuPay App → Select school, student ID → Pay fee instantly (SSLCommerz, bKash, Nagad, cards).  
- Schools → Receive payment in **real time** with **auto-generated invoice & receipt**.  
- AI Agent → Sends **WhatsApp/SMS reminders** to parents about due dates.  
- Transparent **school dashboard** → tracks payments, reduces fraud, and improves trust.  

---

## 🔑 Core Features  
### Phase 1 (Hackathon Build)  
- Parent mobile app (React Native).  
- Laravel API backend → deployed on **Cloud Run Service**.  
- Payment gateway integration (SSLCommerz for BD).  
- Instant invoice + receipt (stored in Firestore + Cloud Storage).  
- AI Studio → generate invoice flow + SMS reminder logic.  

### Phase 2 (Production Ready)  
- School Admin Dashboard (Next.js).  
- Multi-agent AI system (Cloud Run Jobs + Worker Pools):  
  - **Invoice Agent (Gemini):** Generates invoices, receipts.  
  - **Reminder Agent:** Sends SMS/WhatsApp/email reminders.  
- Multi-school support → private schools, madrasahs, universities.  
- Analytics dashboard for fee tracking, default rate, monthly trends.  

---

## ⚙️ Tech Stack  
- **Backend:** Laravel 10.x (API) on **Google Cloud Run**.  
- **Frontend:** React Native (mobile), Next.js (dashboard).  
- **AI:** Gemini + AI Studio for invoice/reminder logic.  
- **Database:** Firestore (primary), optional MySQL for structured data.  
- **Payments:** SSLCommerz (Bangladesh), bKash/Nagad API (future).  
- **Storage:** Cloud Storage (receipts), BigQuery (analytics).  
- **Worker Pools:** Pub/Sub agents for reminders & batch jobs.  

---

## 🏗️ Architecture  
```text
[Parent App] → [Laravel API on Cloud Run] → [SSLCommerz/bKash]  
          ↓  
   [Firestore + Cloud Storage] → [School Dashboard]  
          ↓  
   [AI Agents (Gemini)]  
   - Invoice Bot  
   - Reminder Bot  
