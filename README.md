# IT-ServiceDesk-Hub

A modern, responsive enterprise web application designed to streamline IT service operations. **IT-ServiceDesk-Hub** empowers IT professionals with centralized incident ticketing, hardware/software asset management, real-time SLA tracking, and AI-powered administrative workflows.

---

## 📌 Project Overview

Managing high-volume IT support requests, maintaining SLA compliance, and drafting technical communications can quickly lead to operational bottlenecks. **IT-ServiceDesk-Hub** combines daily IT management workflows with assistive AI utilities to increase first-contact resolution rates and automate repetitive documentation.

---

## 🚀 Key Features

* **Operations Dashboard:** Real-time KPI metrics tracking open incidents, critical SLA breaches ($<2\text{ hrs}$), active hardware assets, and average resolution times.
* **Incident Ticket Queue:** Comprehensive ticketing table with dynamic, color-coded SLA urgency indicators, clickable detail drawers, internal note tracking, and CSV export.
* **Smart AI Email Generator:** Quickly draft contextual emails to end-users, vendors, or executive stakeholders with selectable tones (Professional, Urgent, Apologetic, Technical).
* **Meeting Notes Summarizer:** Transform unstructured standup or incident post-mortem notes into structured action items, decisions, and blockers.
* **AI Task & Rollout Planner:** Deconstruct complex IT objectives (e.g., OS rollouts, cloud migrations) into phased execution roadmaps with risk analysis and progress tracking.
* **Asset & License Management:** Searchable and filterable registry to track company hardware and SaaS subscriptions with assigned owners and compliance statuses.
* **Data Persistence:** Built-in `localStorage` synchronization ensuring all created tickets, assets, and AI drafts persist across browser sessions.
* **Responsible AI Framework:** Embedded disclaimers promoting human-in-the-loop verification before operational execution.

---

## 🛠️ Built With

* **AI Platform:** [Lovable.dev](https://lovable.dev)
* **Frontend:** React, TypeScript, Tailwind CSS
* **UI Components:** Lucide Icons, Shadcn UI / Radix primitives
* **Version Control:** Git & GitHub

---

## 💻 Getting Started

### Prerequisites

Ensure you have [Node.js](https://nodejs.org/) installed on your machine (v18 or higher recommended).

### Installation & Local Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/IT-ServiceDesk-Hub.git
   cd IT-ServiceDesk-Hub
