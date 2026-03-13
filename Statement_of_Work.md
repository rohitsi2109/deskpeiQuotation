# Statement of Work (SOW)

**Project:** US Recruitment Communication Portal (MVP)  
**Client:** Desk Pei   
**Date:** March 14, 2026  

---

## 1. Project Objective
To develop a custom web-based communication portal that allows an Indian recruitment team to manage, assign, and text US-based vendors using dedicated US virtual numbers via the Twilio API, ensuring 10DLC compliance and centralized management.

## 2. Scope of Work
The MVP will consist of two distinct interfaces and a centralized backend:

### A. Admin Interface
- **User Management:** Create and manage Staff accounts.
- **Vendor Management:** Bulk upload vendor contact details (Name, Phone, Category) via CSV.
- **Assignment Logic:** Tool to "Push" or assign specific vendors to specific Staff members.
- **Number Management:** Assign unique Twilio US numbers to specific Staff members.
- **Monitoring:** Read-only access to view all active conversations between Staff and Vendors.

### B. Staff Interface
- **Personal Dashboard:** View of only the vendors assigned to them by the Admin.
- **Real-Time Chat UI:** A WhatsApp-style interface to send and receive SMS.
- **Notification System:** Visual indicators for new incoming messages.
- **Basic Search:** Filter assigned vendors by name or phone number.

### C. Backend & Integration
- **Twilio Integration:** Programmable SMS and Webhooks for real-time message routing.
- **Logic Engine:** System to ensure replies from Vendor X always route back to the assigned Staff member.
- **Database:** Secure storage of contacts, message logs, and user credentials.

## 3. Technical Stack
- **Frontend:** React.js / Vue.js (Responsive Web App).
- **Backend:** Python (FastAPI/Django) or Node.js.
- **Database:** PostgreSQL.
- **Communication:** Twilio SMS API + WebSockets for real-time updates.

## 4. Out of Scope (Future Phases)
- Automated AI-based screening/chatbots.
- Voice calls or Video conferencing.
- Mobile App (iOS/Android) — *Note: Web portal will be mobile-responsive.*
- Integration with external ATS (Applicant Tracking Systems).

## 5. Timeline & Milestones

| Milestone | Deliverable | Timeline |
| :--- | :--- | :--- |
| **Milestone 1** | System Architecture & Twilio/10DLC Setup | Week 1-2 |
| **Milestone 2** | Admin Panel & CSV Upload Functionality | Week 3-4 |
| **Milestone 3** | Staff Chat Interface & Real-time Messaging | Week 5-6 |
| **Milestone 4** | UAT (User Testing), Bug Fixes & Deployment | Week 7-8 |

## 6. Financial Terms
**Total Project Fee:** ₹2,00,000 (Adjustable based on final agreed features).

**Payment Schedule:**
- **30% (₹60,000):** Advance for Project Kickoff.
- **30% (₹60,000):** Upon completion of Milestone 2 (Admin Panel).
- **30% (₹60,000):** Upon completion of Milestone 3 (Staff Chat).
- **10% (₹20,000):** Final Handover and Deployment.

## 7. Client Responsibilities (Direct Costs)
The client is responsible for all third-party costs, which will be billed directly to their accounts:
- **Twilio Account:** Monthly number rental ($1.15/mo) and per-SMS charges.
- **10DLC Registration:** Brand and Campaign vetting fees (~$20-$30 one-time).
- **Hosting:** AWS/DigitalOcean server costs (~$15/month).
