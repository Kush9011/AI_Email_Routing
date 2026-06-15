# AI-Powered Email Routing System

## Overview

This project is an AI-powered email classification and routing platform that automatically analyzes incoming email content and routes it to the appropriate business department using Large Language Models (LLMs).

The solution combines OpenAI GPT, FastAPI, and Streamlit to create an intelligent workflow capable of replacing manual email triage processes commonly found in customer service, IT support, sales operations, and finance teams.

---

## Business Problem

Organizations receive hundreds of emails daily that must be manually reviewed and assigned to the correct department.

Common challenges include:

- Delayed response times
- Manual triage effort
- Incorrect routing
- High operational costs
- Poor customer experience

This solution automates the classification process using AI.

---

## Solution Architecture

```

User Email
↓
Streamlit Frontend
↓
FastAPI Backend
↓
OpenAI GPT Classification Engine
↓
Department Assignment
↓
JSON Response

```

---

## Key Features

### AI-Based Email Classification

Automatically categorizes emails into:

- Sales
- Customer Support
- Technical Support
- Billing & Finance
- HR & Recruitment
- General Inquiry

### Intelligent Decision Making

The AI evaluates:

- Customer intent
- Business context
- Email language
- Request type

and determines the most appropriate department.

### Confidence Scoring

Each classification includes:

- Assigned Department
- Confidence Score
- Reasoning Explanation

### REST API

FastAPI backend exposes endpoints for integration with:

- Service Desk Platforms
- CRM Systems
- ERP Systems
- Workflow Automation Tools
- Power Automate
- UiPath

---

## Technology Stack

### Backend

- FastAPI
- Python
- OpenAI API
- Pydantic

### Frontend

- Streamlit

### AI

- GPT-4o-mini
- Prompt Engineering
- Natural Language Processing

### Integration

- REST APIs
- JSON

---

## Project Structure

```

project/
│
├── backend.py
├── frontend.py
├── requirements.txt
└── .env

```

---

## API Endpoint

### Route Email

**POST**

```

/route-email

````

### Request

```json
{
  "email_content": "I would like a refund for my recent purchase."
}
````

### Response

```json
{
  "Department": "Customer Support",
  "Confidence": "95%",
  "Reason": "Email contains refund request."
}
```

---

## Installation

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure Environment

Create a `.env` file:

```env
OPENAI_API_KEY=your_api_key_here
```

### Start Backend

```bash
uvicorn backend:app --reload
```

### Start Frontend

```bash
streamlit run frontend.py
```

---

## Sample Use Cases

### Customer Support

Input:

```
I received a damaged product and would like a replacement.
```

Output:

```json
{
  "Department": "Customer Support"
}
```

### Technical Support

Input:

```
The application crashes whenever I try to upload a file.
```

Output:

```json
{
  "Department": "Technical Support"
}
```

### Sales

Input:

```
Can we schedule a product demonstration next week?
```

Output:

```json
{
  "Department": "Sales"
}
```

---


---

## Skills Demonstrated

* Large Language Model Integration
* AI-Powered Automation
* FastAPI Development
* REST API Design
* Prompt Engineering
* Natural Language Processing
* Workflow Automation
* JSON Processing
* Frontend Development
* Enterprise Application Architecture

---

## Business Value

* Reduced manual email triage effort
* Faster response times
* Improved routing accuracy
* Enhanced customer experience
* Scalable automation architecture
* Demonstrates practical enterprise AI adoption

```
