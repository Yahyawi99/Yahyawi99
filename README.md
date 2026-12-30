# Hey, I'm Yassine Yahyawi 👋 | Data Engineering & AI

Final-year Master's student in **Big Data & IoT** at **ENSAM Casablanca**, currently seeking a **PFE Internship in Data Engineering and AI**. Experienced in building end-to-end data pipelines (ETL/ELT, Kafka, Spark Structured Streaming, Data Lakes), applied Machine & Deep Learning (TensorFlow/Keras, LLMs), data modeling (SQL, PostgreSQL, HDFS/HBase), and cloud deployment (Docker, AWS EC2, CI/CD).

---

## 🧰 Skills & Technologies

| Category | Technologies |
|---|---|
| **Data Engineering & Big Data** | Python · SQL · Pandas · Apache Kafka · Spark Structured Streaming · Hadoop (HDFS) · HBase · Data Lake · ETL/ELT · Data Quality |
| **AI & Data Science** | Machine & Deep Learning (TensorFlow/Keras) · LLMs · VLMs · Prompt Engineering · Generative AI |
| **Databases & Modeling** | PostgreSQL · MySQL · MongoDB · Supabase · Prisma ORM · Drizzle ORM · Schema Modeling · Migrations |
| **Cloud, DevOps & Tools** | AWS (EC2) · Docker · Docker Compose · GitHub Actions (CI/CD) · Git · GitHub |
| **Backend, Web & Visualization** | Java · Spring Boot (JWT) · Node.js · Express.js · REST APIs · TypeScript · JavaScript · Next.js · React · Better Auth · Power BI · Streamlit |

---

## 📂 Featured Projects

### 🧠 AI Solution for Adaptive Learning *(In Progress)*
Currently building an AI-powered adaptive learning platform that personalizes learning paths, content, and feedback based on individual learner progress and performance.

---

### 📡 Livestream Audience Anomaly Detection
*Python · Apache Kafka · Spark Structured Streaming · Pandas · NumPy · TensorFlow/Keras · Streamlit · Backblaze B2 · Docker*

A real-time Big Data and Deep Learning pipeline for detecting viewbot activity and anomalous audience behavior on livestreams.

- **Ingestion (ETL/ELT):** Collects up to 1,000 livestreams per minute via the Twitch Helix API (up to 1.4M snapshots/day), timestamped and published to Apache Kafka.
- **Data Lake & Streaming:** Built a Bronze-layer Data Lake on S3-compatible object storage (RustFS, Backblaze B2) archiving raw data as Gzip-compressed JSONL, processed via Spark Structured Streaming in Docker.
- **Data Quality & ML:** Cleaned and structured time-series data with Pandas and NumPy to train an LSTM Autoencoder (TensorFlow/Keras) for anomaly detection.
- **Monitoring:** Built a Streamlit dashboard to visualize live streams and track detected audience anomalies.

🔗 [View on GitHub](https://github.com/Yahyawi99/Livestream-Viewbot-Detection)

---

### 🔍 Falcon Eye – OSINT & Conflict Intelligence Platform
*Hadoop (HDFS) · HBase · Spring Boot · MySQL · React · Docker · AWS EC2*

A Big Data platform for collecting, processing, storing, and visualizing conflict-related events across the MENA region.

- **Distributed Storage:** Cleaned, structured, and imported 400,000+ ACLED conflict events into HDFS/HBase via `ImportTsv`, with interactive geographic visualization.
- **NoSQL Modeling:** Designed HBase row keys for country-prefix scans without full table scans, powering on-demand aggregations (country totals, yearly trends, event types).
- **API & Cloud Deployment:** Built a JWT-secured Spring Boot REST API, MySQL database, and React dashboard; containerized with Docker and deployed on AWS EC2.

🔗 [View on GitHub](https://github.com/Yahyawi99/falcon-eye)

---

## 🧑‍💼 Experience

### Full-Stack Developer Intern — FeverTokens (Web3)
*April 2025 – September 2025 · Remote (English-speaking Agile team)*

- **Data Modeling:** Designed and evolved relational schemas (entities, relationships, migrations) using PostgreSQL, Supabase, and Drizzle ORM.
- **Backend & Security:** Built production features with Next.js and TypeScript, including REST APIs, server-side validation, and role-based access control via Better Auth.
- **Architecture & Collaboration:** Contributed within a `pnpm` monorepo with shared packages; owned features end-to-end and participated in daily standups and code reviews in English.

---

## 📚 Currently Reading

<table>
  <tr>
    <td width="130" align="center">
      <img src="https://covers.openlibrary.org/b/isbn/9781449373320-M.jpg" alt="Designing Data-Intensive Applications by Martin Kleppmann" width="110" />
    </td>
    <td>
      <strong>Designing Data-Intensive Applications</strong><br />
      <em>by Martin Kleppmann</em><br /><br />
      Deepening my understanding of the fundamental principles behind reliable, scalable, and maintainable data systems—from storage engines and replication to partitioning, stream processing, and distributed consensus.
    </td>
  </tr>
</table>

---

## 🎓 Education & Certifications

- **Master's Degree in Big Data & IoT** — ENSAM Casablanca *(Sept. 2025 – Present)*
- **Bachelor's Degree in Mathematics & Computer Science (SMI)** — Université Hassan II, Casablanca *(Sept. 2021 – July 2025)*
- **Certification:** AWS Certified Cloud Practitioner
- **Languages:** Arabic · English · French

---

## 📫 Get in Touch

- 📧 Email: yassinyahyawi26@gmail.com
- 🌐 Portfolio: [yassin-yahyawi.vercel.app](https://yassin-yahyawi.vercel.app/)
- 🧑‍💻 GitHub: [github.com/Yahyawi99](https://github.com/Yahyawi99)
- 💼 LinkedIn: [linkedin.com/in/yassine-yahyawi-90556321a](https://www.linkedin.com/in/yassine-yahyawi-90556321a/)

---

## 📊 GitHub Stats

[![GitHub Streak](https://streak-stats.demolab.com/?user=Yahyawi99&theme=dark)](https://git.io/streak-stats)

<a href="https://github.com/Yahyawi99" align="left">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Yahyawi99&langs_count=10&title_color=FFA500&text_color=ffffff&icon_color=FFA500&bg_color=1A1B27&hide_border=true&locale=en&custom_title=Top%20Languages" alt="Top Languages" />
</a>
