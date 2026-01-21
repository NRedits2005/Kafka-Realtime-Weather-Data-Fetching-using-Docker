
# 🌦️ Real-Time Weather Data Pipeline using Kafka & PostgreSQL

This project implements a **real-time data streaming pipeline** using **Apache Kafka**, **PostgreSQL**, and **Python**, all orchestrated with **Docker Compose**. Weather data is fetched periodically from a public API, streamed through Kafka, consumed at fixed intervals, and stored in a PostgreSQL database for further analysis and machine learning.

---

## 🚀 Project Overview

- **Producer** fetches live weather data every **5 seconds**
- **Kafka** acts as the message broker
- **Consumer** polls Kafka every **5 seconds**
- **PostgreSQL** stores structured weather data
- Fully **Dockerized** setup for easy deployment

---

## 🧱 Architecture

Weather API → Kafka Producer → Kafka Topic → Kafka Consumer → PostgreSQL

---

## 🛠️ Tech Stack

- **Python 3.10**
- **Apache Kafka (Confluent Platform)**
- **PostgreSQL 14**
- **Docker & Docker Compose**
- **kafka-python**
- **psycopg2**
- **pandas (for analysis)**

---

## 📂 Services

- **Zookeeper** – Kafka coordination
- **Kafka Broker** – Message streaming
- **Producer** – Sends weather data to Kafka
- **Consumer** – Reads data from Kafka and inserts into DB
- **PostgreSQL** – Persistent storage

---

## ⏱️ Key Features

- Time-controlled producer & consumer (5-second intervals)
- Reliable Kafka polling using `poll()`
- Automatic table creation
- Docker network–safe configuration
- Ready for ML & analytics

---

## ▶️ How to Run

### 1️⃣ Start the system
```bash
docker-compose up --build -d
```

### 2️⃣ Verify containers
```bash
docker ps
```

### 3️⃣ Check PostgreSQL data
```bash
docker exec -it postgres psql -U user -d nrdb
SELECT * FROM weather_data;
```

---

## 📊 Sample Table Schema

```sql
weather_data (
  id SERIAL PRIMARY KEY,
  city TEXT,
  temperature FLOAT,
  condition TEXT,
  timestamp TIMESTAMP
)
```

---

## 🧠 Learning Outcomes

- Real-time data ingestion with Kafka
- Docker-based microservice orchestration
- Producer–consumer design pattern
- Database integration for streaming data
- Foundation for ML & dashboards

---

## 📈 Future Enhancements

- Add humidity & pressure fields
- Train ML models on stored data
- Build Streamlit dashboard
- Kafka KRaft (Zookeeper-less) mode
- Data aggregation & windowing

---

## 👨‍💻 Author

**Naveen Raj**  
Real-Time Data Engineering | Kafka | Python | Docker

---

⭐ If you found this project useful, give it a star!
