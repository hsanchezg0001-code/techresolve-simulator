# TechResolve — Entry-Level IT Help Desk Simulator

An interactive Tier 1 IT help desk ticketing and guided troubleshooting simulator built for entry-level IT support training.

## Key Features
* **IT Support Overview Dashboard:** Live ticket metrics, category breakdowns, 7-day intake trends, and technician workload summaries.
* **Employee Portal:** Self-service ticket submission with priority selection, status tracking, and simulated employee switching.
* **Technician Dashboard:** Searchable and filterable ticket queue with assignment controls, status workflows, private technician notes, troubleshooting step logs, and resolution verification.
* **Guided Troubleshooting & Assessments:** Interactive branching diagnostic scenarios (account lockouts, Wi-Fi connectivity, software installs, driver issues, and phishing reports) with both Learning Mode and graded Assessment Mode.
* **Supporting Help Desk Modules:** Simulated Time Clock (duty status enforcement), Communications Center, Troubleshooting Assistant, Cybersecurity Awareness training, and a searchable Knowledge Base.

## How to Run
1. Download or clone this repository.
2. Double-click `TechResolve-Final.html` to open it directly in any modern web browser (Chrome, Edge, Firefox, or Safari).
3. All tickets, notes, and training progress are saved locally in your browser via `localStorage`—no backend server or build step is required to run the simulator.

## Project Structure
* `TechResolve-Final.html` — Self-contained React + Tailwind CSS application including all UI views, simulated ticket data, branching scenarios, and Knowledge Base articles.

## Roadmap
* User registration, login, email verification, and password recovery
* Individual student profiles and cross-device training progress sync
* Database security policies and production deployment
