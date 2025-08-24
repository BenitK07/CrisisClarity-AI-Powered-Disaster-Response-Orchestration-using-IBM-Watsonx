# CrisisClarity – AI-Powered Disaster Response Platform

CrisisClarity is an **AI-driven disaster response system** built on **IBM Watsonx Orchestration**.  
It orchestrates multiple AI agents to help citizens and rescue teams with **real-time crisis intake**, **resource coordination**, **volunteer management**, and **multilingual emergency communication**.

---

## 🚀 Features

- **9 Orchestrated AI Agents**:
  - `AskHelp` – Collects citizen requests
  - `ResourceFinder` – Finds nearby shelters/resources
  - `ReliefInfo` – Provides safety instructions
  - `RoutePlanner` – Suggests safe & fast rescue routes
  - `VolunteerCoord` – Manages volunteer signups and assignments
  - `SupplyChain` – Tracks relief inventory and delivery
  - `LiveData` – Pulls live weather, traffic, or flood-level data via APIs
  - `EmergencyComms` – Generates multilingual SMS/WhatsApp alerts
  - `CrisisClarity (Coordinator)` – Orchestrates all agents together

- **45+ Tools** defined through YAML files for modular functionality.
- **Knowledge Integration**: Agents use PDFs, CSV, XLSX files for contextual understanding.
- **Multilingual Support**: Handles multiple languages for citizen intake.
- **LLM Integration**: Uses [Llama 3 40B model] for natural language understanding.

---

## 🏗 Architecture

- **Watsonx Orchestration**: Manages agent workflows and execution.
- **Tool Catalog + Prebuilt Orchestration Agents**: Ensures modular scalability.
- **YAML-based Agent Definition**: Each agent’s tools and functionality are defined in YAML.
- **Knowledge Base**: Context data from PDFs, CSVs, and XLSX files.
- **APIs**: Live data integration (e.g., OpenWeatherMap, traffic APIs).

---

## 📂 Example YAML Structure

```yaml
openapi: 3.0.3
info:
  title: crisis_management_tools
  version: 1.0.0
paths:
  /classify_request:
    post:
      summary: Classify crisis request
      ...
