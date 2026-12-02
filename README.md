<div align="center">

  <p align="center">
    <b>Systems Engineering @ Universidad EAFIT (100% Merit Scholar)</b> • Medellín, Colombia 🇨🇴
  </p>

  <!-- Social & Portfolio Badges -->
  <p align="center">
    <a href="[https://www.linkedin.com/in/juan-manuel-lopera](https://www.linkedin.com/in/jmloperas)">
      <img src="[https://img.shields.io/badge/LinkedIn-Juan_Manuel_Lopera-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white](https://img.shields.io/badge/LinkedIn-Juan_Manuel_Lopera-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)" alt="LinkedIn" />
  </p>

</div>

---

### My Engineering Career:

```yaml
role: "Software Engineer — Backend, Cloud Architecture & Applied AI"
education: "B.S. in Systems Engineering @ Universidad EAFIT (Class of 2028 | 100% Scholarship)"
production_impact:
  flagship_system: "FootDex (~100,000 active users across 11,500+ Discord servers)"
  current_build: "BaseKids — AI Parental Safety Platform on GCP (Fundación Colombia Somos Todos)"
core_focus:
  - "High-Concurrency Asynchronous Backends & Layered Software Architecture"
  - "Cloud Infrastructure & Containerization (AWS, GCP, Docker, Linux)"
  - "Distributed Data Pipelines (PySpark, Medallion ETL) & Applied LLM Systems (RAG, LoRA)"
```

---

### Featured Production & Architecture Work

<table>
  <tr>
    <td width="50%" valign="top">
      <h3> <a href="[https://github.com/JLopera10/FootDex](https://github.com/JLopera10/FootDex)">FootDex</a> <code>100K+ Users</code></h3>
      <p><b>High-Concurrency Collectible Platform</b></p>
      <ul>
        <li><b>Layered Architecture:</b> Asynchronous Python engine (<code>discord.py</code>, <code>Tortoise ORM</code>, <code>asyncpg</code>) decoupled into <i>Bootstrap</i>, <i>Core</i>, <i>Features</i>, and a standalone <code>Django + Uvicorn</code> Admin Panel sharing a unified <b>PostgreSQL</b> database.</li>
        <li><b>DB & Latency Optimization:</b> Eliminated <code>N+1</code> queries and <code>LIMIT/OFFSET</code> table re-scans via ID-first indexing with on-demand batch fetching, plus an image-generation cache layer.</li>
        <li><b>Ops:</b> Dockerized deployment on DigitalOcean Linux with automated Patreon webhook fulfillment.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3> BaseKids <code>In Progress</code></h3>
      <p><b>AI-Powered Mobile Parental Safety App</b></p>
      <ul>
        <li><b>Institutional Collaboration:</b> Engineered in a 3-developer team under <i>Fundación Colombia Somos Todos James Rodríguez</i>.</li>
        <li><b>Cloud & AI Pipeline:</b> Designing scalable inference and backend services on <b>Google Cloud Platform (GCP)</b> for multimodal risk analysis (text, image, video).</li>
        <li><b>Privacy-First Design:</b> Hybrid on-device preprocessing paired with stateless cloud evaluation to minimize latency and avoid data retention.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3> Multimodal AI Personal Shopper</h3>
      <p><b>Fine-Tuned LLM + Hybrid RAG System</b></p>
      <ul>
        <li><b>Model & Retrieval:</b> Fine-tuned <code>Qwen2.5-1.5B-Instruct</code> with <b>LoRA</b> paired with hybrid BM25 + dense vector RAG over Spanish retail corpora.</li>
        <li><b>LLMOps Observability:</b> Live tracking of latency, tool-usage rate, and retrieval metrics via <b>MLflow</b> and <b>Weights & Biases</b> on Hugging Face Spaces.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3> <a href="[https://github.com/JLopera10/juanma-camila-aire-emr](https://github.com/JLopera10/juanma-camila-aire-emr)">AWS EMR Air Quality</a> & Medallion ETL</h3>
      <p><b>Distributed Big Data Engineering</b></p>
      <ul>
        <li><b>Cloud Lakehouse:</b> Distributed environmental telemetry processing built on <b>AWS EMR (Apache Spark)</b>, <b>S3</b>, <b>Glue</b>, and <b>Athena</b>.</li>
        <li><b>Data Quality Pipeline:</b> Multi-hop <i>Bronze → Silver → Gold</i> pipeline in Python, Pandas, and Parquet validating <b>3.72M+</b> NYC TLC trip records.</li>
      </ul>
    </td>
  </tr>
</table>

---

### Technology Stack & Tools

<div align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=py,java,cpp,js,ts,react,html,css&perline=8" alt="Languages & Frontend" />
  </a>
  <br />
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=django,fastapi,postgres,aws,gcp,docker,linux,git,pytorch,vscode,discordjs&perline=11" alt="Backend, Cloud & Tools" />
  </a>
</div>
