## Hi, I'm Nart 👋

Computer Science student at the **University of Prishtina** (FSHMN), based in Prishtina, Kosovo.

I build **backend systems**, mostly in **Java**, and I'm exploring **distributed systems** and **DevOps**. I like understanding how things work under the hood, so I tend to build them from scratch.

### 🔨 Currently building
**[raft-kv](https://github.com/nartgrapci-maker/raft-kv)**: a distributed key-value store built on the Raft consensus algorithm, written from scratch with Java sockets and threads. Leader election and log replication work: writes are committed once a majority has them, and a restarted node catches up automatically. Coming next: an HTTP API with Spring Boot, then a live dashboard and a chaos mode that kills nodes so you can watch the cluster recover.

### 🌐 Distributed systems projects
- **[Task Battle System](https://github.com/nartgrapci-maker/Task-Battle-System)** (team of 3): a real-time quiz battle between players on different laptops. Four independent Java services talk over **sockets** and **Java RMI**, with live scoreboards, two tasks open at once, heartbeat-based disconnect detection, and a Swing GUI
- **[Konsultimet](https://github.com/nartgrapci-maker/Konsultime-Consulting-System-)** (team of 3): a client–server system for booking consultation hours with professors. Thread-pool server, synchronized booking logic so two students can never take the same slot, SQLite storage, SHA-256 password hashing, an audit log, and a JavaFX client that updates live

### 📂 Other projects
- **[HybridWatch](https://github.com/elmondvishi-dotcom/hybridwatch)** (EDTH Pristina defense-tech hackathon, team of 4): an AI-powered OSINT tool that groups online posts about the Western Balkans into narratives and flags coordinated disinformation campaigns, explaining why each alert was raised. My part was the detection model, which I built with AI-assisted coding, and testing it on thousands of posts across a simulated scenario of 200 events
- **[Texas Hold'em](https://github.com/nartgrapci-maker/Zhvillimi-i-Lojerave.-Texas-Hold-em-Black-Jack-)**: a poker game against computer opponents, built in Java with a team of three
- **[Hotel Booking Database](https://github.com/nartgrapci-maker/hotel-booking-database)**: a MySQL/MariaDB database for running a hotel, with stored procedures for bookings, check-in/out and invoicing, plus reporting views
- **[Web programming exercises](https://github.com/nartgrapci-maker/FSHMN-ProgramimiNeWWW-NartGrapci)**: HTML and CSS coursework
- **[UBT University 2.0](https://github.com/nartgrapci-maker/UBT-University-2.0-Project)**: UX research and a redesign prototype for a university website

### 🧰 Tools I use
Java (sockets, threads, RMI, JavaFX, Swing) · SQL (MySQL/MariaDB, SQLite) · Python · HTML/CSS · JavaScript · React · Git

### 🌱 Currently learning
- **DevOps:** Docker, Linux and bash, CI with GitHub Actions
- **Backend:** Spring Boot, for raft-kv's HTTP API

### 👀 Also interested in
- **AI**, especially applied to security and real backend systems
- **Cybersecurity**, especially cryptography. I've built AES and SHA-256 client–server apps in Java for a course
