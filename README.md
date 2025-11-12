##Intelligent Log Insights API  
*A Cloud-Native Observability Platform on Azure*

This project provides an API-driven solution that analyzes and visualizes logs intelligently using *FastAPI, **Azure Functions, and **Azure Cognitive Search*.

---

## Overview  
Modern systems generate massive logs that are hard to analyze.  
This project builds an intelligent backend to:  
- Ingest and process logs in real time  
- Detect anomalies automatically  
- Enable semantic log search  
- Automate alerts and monitoring

---

## Tech Stack  
- FastAPI  
- Azure Service Bus & Functions  
- Azure Cosmos DB  
- Azure Cognitive Search  
- Azure Monitor, Log Analytics, Logic Apps  

---

## API Endpoints  
| Method | Endpoint | Description |
|--------|-----------|-------------|
| GET | /logs | Fetch filtered logs |
| GET | /analytics/errors | Get top recurring errors |
| POST | /search | Semantic search on logs |
| GET | /health | System status overview |

---

## Setup  
```bash
git clone https://github.com/yourusername/intelligent-log-insights-api.git
cd intelligent-log-insights-api
pip install -r requirements.txt
uvicorn app.main:app --reload
