# Hi, I'm Tesfahun Kassahun 👋

### Backend Software Engineer | Go | C#/.NET | Cloud & Security

I am a Software Engineer focused on designing and building scalable, reliable, and secure backend systems.

I enjoy solving complex engineering problems, developing APIs, working with distributed systems, and building software that addresses real-world challenges.

My primary areas of interest include backend engineering, cloud infrastructure, application security, and AI-assisted software engineering.

---

## 🚀 About Me

- 💻 Backend-focused Software Engineer working with Go and C#/.NET.
- 🏗️ Experienced in developing REST APIs, MicroService and backend applications.
- ☁️ Interested in cloud infrastructure, Docker, Kubernetes, and CI/CD.
- 🔐 Security-aware developer interested in application and infrastructure security.
- 🤖 Experience with LLM evaluation and AI-assisted software engineering.
- 🌱 Continuously improving my knowledge of distributed systems, system design, and software architecture.

---

## 🛠️ Technical Skills

### Programming Languages
- Go
- C#
- JavaScript
- Python

### Backend Development
- ASP.NET Core
- Node.js
- REST APIs
- Entity Framework Core
- Django

### Databases
- PostgreSQL
- SQL Server
- MySQL

### Cloud & DevOps
- Microsoft Azure
- Docker
- Kubernetes
- GitHub Actions
- CI/CD

### Security
- Secure API Development
- Authentication & Authorization
- Application Security
- Kubernetes Security

### Other Interests
- Distributed Systems
- System Design
- Machine Learning
- LLM Evaluation

---

## ⭐ Featured Projects

Here are some of the projects that demonstrate my engineering experience and technical interests.


### 1. 🔐 Simple C2 Server and Agent — Security Research Lab

**Technologies:** Go, Python, HTTP, Concurrent Programming

An educational Command-and-Control (C2) architecture demonstrating communication between a Python-based server and Go-based agents in controlled security testing environments.

The project explores the fundamental components of a polling-based C2 communication model, including agent registration, session identification, server-side state management, command queuing, and execution-result reporting.

**Key Engineering Concepts:**
- **Cross-language communication:** Implemented a communication workflow between a Python server and Go agents using HTTP.
- **Agent Registration:** Designed a registration mechanism that identifies agents using hostname information and server-issued session identifiers.
- **Session Management:** Implemented in-memory agent tracking with hostname, status, session information, and last-seen timestamps.
- **Command Queuing:** Developed server-side mechanisms for assigning pending commands to individual agents or all registered agents.
- **Concurrent Server Processing:** Used a threaded Python HTTP server to handle requests from multiple agents.
- **Polling-Based Communication:** Implemented periodic HTTP communication for exchanging commands and execution results.

**Architecture:**
- Python server: Handles agent registration, session validation, agent tracking, and command management.
- Go agent: Communicates with the server, retrieves assigned commands, and reports execution results.
- HTTP protocol: Provides the communication mechanism between the server and agents.

**Security Focus:**  
Explores C2 communication architecture and endpoint behavior for educational security research and authorized testing in isolated environments.

**Repository:** [View Source Code](https://github.com/Matesfu/c2-server-client)

**Usage:** Intended exclusively for controlled security labs and explicitly authorized security assessments.


### 2. 🏆 WinCup — Real-Time World Cup Social Game

**Technologies:** Next.js 16, TypeScript, React, Tailwind CSS, Supabase, PostgreSQL, Vercel, Playwright

WinCup is a social tournament prediction game designed for groups of friends (4–8 players) during the FIFA World Cup or other knockout competitions.

The application allows a host to create a game room, select participating countries, and invite friends to join. A cryptographically secure random draw assigns each participant a country. As tournament results are updated, players compete to see whose assigned country survives the longest.

The project explores the development of a modern, cloud-hosted application with real-time capabilities, secure database access, authentication, and automated tournament-result processing.

**Key Engineering Features:**

- **Full-Stack Architecture:** Built with Next.js App Router, TypeScript, React Server Components, and server-side application logic.
- **Database Design:** Designed a PostgreSQL-backed data model using Supabase, including database migrations, constraints, indexes, and seeded country records.
- **Authentication:** Integrated Supabase Auth with anonymous authentication and optional email magic-link authentication.
- **Real-Time Communication:** Uses Supabase Realtime to support live updates across participants in a game room.
- **Secure Random Assignment:** Designed a cryptographically secure country-assignment mechanism for the tournament draw.
- **Access Control:** Implements Row-Level Security (RLS) and server-side write operations to protect game data and sensitive database fields.
- **External API Integration:** Uses the football-data.org REST API as the source for tournament match results.
- **Scheduled Processing:** Integrates Vercel Cron for scheduled football-data ingestion.
- **Automated Testing:** Includes Jest, React Testing Library, SQL schema assertions, and Playwright end-to-end testing.
- **Cloud Deployment:** Designed for deployment on Vercel with Supabase-managed backend infrastructure.

**Architecture & Technologies:**

- Frontend & Application Framework: Next.js 16, TypeScript, React
- Styling: Tailwind CSS 4
- Database: Supabase PostgreSQL
- Authentication: Supabase Auth
- Real-Time Infrastructure: Supabase Realtime
- External Data: football-data.org REST API
- Scheduled Jobs: Vercel Cron
- Hosting: Vercel
- Testing: Jest, React Testing Library, Playwright

**Repository:** [View Source Code](https://github.com/Matesfu/winCup)

**Purpose:** An educational and entertainment-focused software engineering project. It does not handle, hold, or process payments.



### 3. NF Flowmeter — Network Flow Feature Extractor

A Zeek-based network traffic analysis tool that extracts **53 NF-v3 NetFlow v9 features** from PCAP files or live network traffic, producing structured JSON output compatible with machine-learning models trained on the NF-CSE-CIC-IDS2018-v3 dataset.

**Key Features:**
- Extracts 53 network flow features, including IP addresses, ports, packet and byte counts, flow duration, throughput, TCP flags, retransmissions, and inter-arrival-time statistics.
- Captures application-layer information from protocols such as DNS, HTTP, FTP, and ICMP.
- Uses Zeek's packet and connection events to track network flows and calculate their features.
- Implements memory-efficient inter-arrival-time calculations using Welford's online algorithm.
- Exports structured JSON records and includes a Python utility to merge extracted features with connection logs and export dataset-compatible CSV files.
- Supports offline PCAP analysis and live network capture on native Linux.

**Technologies:** Zeek, Zeek Scripting, Python, Network Traffic Analysis, NetFlow v9, JSON, Machine Learning, Intrusion Detection Systems (IDS).
**Repository:** [View Source Code](https://github.com/Matesfu/nf-flowmeter)

---

## 🎯 Areas of Interest

- Backend Engineering & Distributed Systems
- Cloud-Native Applications
- Application & Infrastructure Security
- API Design & System Architecture
- AI-Assisted Software Engineering

---


## 🤝 Let's Connect

<p align="left">
  <a href="https://www.linkedin.com/in/tesfahun-kassahun/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:tesfu27kassahun@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact_Me-red?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  <a href="https://github.com/Matesfu" target="_blank">
    <img src="https://img.shields.io/badge/GitHub-Visit_Profile-black?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
</p>


I'm always interested in connecting with engineers, collaborating on meaningful projects, and exploring challenging software engineering opportunities.


