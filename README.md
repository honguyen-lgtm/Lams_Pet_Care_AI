# Lam's Pet Care – AI-Powered Business Management System

## Project Overview

An AI-powered customer service and booking management application designed for a small pet care business. This project demonstrates practical experience with large language models (LLMs), API integration, workflow automation, data management, and responsible AI.

## Key Features

- AI-powered customer service chatbot
- Gemini API integration
- JSON-based business knowledge base
- Conversation memory
- Automated pricing through function calling
- Booking submission and validation
- Duplicate booking detection
- Persistent Google Drive storage
- Administrative dashboard with operational KPIs
- Human-in-the-loop booking approval

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application development |
| Gemini API | LLM integration |
| JSON | Structured business information |
| Pandas | Data management and analysis |
| Gradio | Customer and admin interfaces |
| Google Colab | Development environment |
| Google Drive | Persistent storage |

## Responsible AI and Governance

- Restricts responses to provided business information.
- Uses deterministic Python functions for pricing calculations.
- Requires human approval for booking requests.
- Incorporates input validation and duplicate detection.
- Uses simulated customer data for testing.

## Limitations

This application is a functional prototype developed for educational and portfolio purposes. It requires additional authentication, security controls, availability validation, and production hosting before customer deployment. LLM responses may also contain inaccuracies.

## Skills Demonstrated

API integration, generative AI, prompt engineering, function calling, Python programming, data validation, business analytics, workflow automation, and human oversight.

## Application Screenshots

### AI Customer Service Chatbot


<img width="458" height="482" alt="image" src="https://github.com/user-attachments/assets/54c1df1c-3c68-4af5-a614-f2d76dd8cf52" />

The Gemini-powered AI assistant answers customer
inquiries using a structured JSON knowledge base.

### Customer Booking Management

<img width="444" height="460" alt="image" src="https://github.com/user-attachments/assets/1f8b7ad6-292d-40c4-8343-4a89068c0238" />

Customers can submit booking inquiries through an
interactive form. The application validates inputs
and saves booking requests to persistent cloud
storage for owner review and approval.

### Duplicate Booking Detection

<img width="417" height="472" alt="image" src="https://github.com/user-attachments/assets/328b7a7f-b545-4bcd-9b6d-a77a3e8ffbb7" />

The application uses Python and Pandas to identify
duplicate booking inquiries before saving them,
improving data integrity and preventing redundant
records.

### Admin Dashboard and Human-in-the-Loop Approval

<img width="428" height="497" alt="image" src="https://github.com/user-attachments/assets/a7818feb-6724-4b76-8d81-28722f852455" />


The administrative dashboard tracks booking inquiries
and dynamically updates operational KPIs. The business
owner can approve or decline booking requests,
ensuring human oversight of booking decisions.
