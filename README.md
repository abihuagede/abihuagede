# Abihu Kwashie Agede
 
**Full-stack developer in Ghana, building business systems with Flutter, FastAPI and PostgreSQL.**
 
I work at Solution Technologies Limited (SolutecGH), where I take products from the first database table to the deployed app: mobile and web clients, APIs, real-time features, and the pipeline that ships them.
 
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/abihu-agede-0517b3352/)
[![Email](https://img.shields.io/badge/Email-abihuagede12%40gmail.com-24292f?style=flat-square&logo=gmail&logoColor=white)](mailto:abihuagede12@gmail.com)
![Open to work](https://img.shields.io/badge/Open_to-new_opportunities-1a7f37?style=flat-square)
 
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
 
## Selected work
 
### Solutec PNR
 
A business operations platform covering products, inventory, orders, customers, resellers and support. Source not public.
 
- **Three Flutter front ends** (customer, admin, support) on one FastAPI backend, with role-based access control
- **Real-time support chat** over WebSockets, with staff presence, SLA deadlines, and automatic escalation from support staff to sub-admin to super admin
- **Serialized inventory** that tracks each physical unit by its own serial number
- **Automated deployment** with Docker Compose, GitHub Actions, database migrations and health checks
 
```mermaid
flowchart LR
    A[Customer app] --> F
    B[Admin app] --> F
    C[Support app] --> F
    F[FastAPI<br/>REST + WebSockets] --> P[(PostgreSQL)]
    F --> W[Background workers]
```
 
`Flutter` `FastAPI` `PostgreSQL` `SQLAlchemy` `Alembic` `WebSockets` `Docker` `Nginx`
 
### WhatsApp Education Bot
 
An AI tutor that students use entirely inside WhatsApp. Source not public.
 
- **Guided lessons** that explain, ask follow-up questions and evaluate the student's answers
- **Curriculum-aware responses** with past questions and memory of each student's conversation
- **Tracked message states** from received to completed, to help avoid processing the same webhook event twice
 
`Python` `WhatsApp Cloud API` `AI APIs` `Webhooks`
 
### [Phishzil](https://github.com/Aolixi19/Phishzil)
 
A phishing and scam detection project built by a team of three. I worked on the Flutter mobile app, including sign-up, login and email verification.
 
`Flutter` `Dart` `Firebase Auth`
 
## Toolbox
 
| Area | Tools |
| :--- | :--- |
| **Languages** | Python, Dart, JavaScript, PHP, SQL |
| **Mobile and web** | Flutter, Flutter Web |
| **Backend** | FastAPI, Node.js, REST APIs, WebSockets, background workers |
| **Data** | PostgreSQL, MySQL, Firebase, SQLAlchemy, Alembic |
| **Infrastructure** | Docker, GitHub Actions, Nginx, Linux |
| **Integrations** | WhatsApp Cloud API, AI APIs, SMS gateways |
 
**Currently deepening:** system architecture, automated testing, cloud infrastructure and observability.
 
## Get in touch
 
I'm open to full-stack, backend and Flutter roles. The quickest way to reach me is [email](mailto:abihuagede12@gmail.com) or [LinkedIn](https://www.linkedin.com/in/abihu-agede-0517b3352/).
 
