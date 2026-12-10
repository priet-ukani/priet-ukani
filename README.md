<div align="center">

<!-- Profile banner is hosted in this repository to avoid third-party image failures. -->
<img src="https://raw.githubusercontent.com/priet-ukani/priet-ukani/main/assets/profile-banner.svg" width="100%" alt="Priet Ukani — Software Engineer">

### 👋 Hi, I'm Priet!

**B.Tech + M.S. in Computer Science @ IIIT Hyderabad** · Class of 2027 · **CGPA: 9.29/10**

<p>
  <a href="mailto:prietukani29@gmail.com"><img src="https://img.shields.io/badge/Email-Say%20Hello-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://www.linkedin.com/in/prietukani/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://codeforces.com/profile/prietukani"><img src="https://img.shields.io/badge/Codeforces-Candidate%20Master%20%7C%201906-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white" alt="Codeforces"></a>
  <a href="https://github.com/priet-ukani"><img src="https://img.shields.io/badge/GitHub-Explore%20Projects-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
</p>

<img src="https://komarev.com/ghpvc/?username=priet-ukani&style=flat-square&color=243B55&label=PROFILE+VIEWS" alt="Profile views">

</div>

---

## 🧭 About Me

I enjoy building **reliable backend systems, distributed infrastructure, and data-intensive applications**. My experience spans production engineering internships, systems projects, machine learning, and competitive programming.

- 🎓 Pursuing **B.Tech + M.S. in CSE** at IIIT Hyderabad, graduating **July 2027**.
- 💻 Software Engineering intern experience at **Uber** and **Stripe**.
- 🏅 **ACM-ICPC Regionalist — All India Rank 83** · **Codeforces Candidate Master — 1906**.
- 👨‍🏫 Teaching Assistant / mentor for **Computer Programming** and **Data Structures & Algorithms**.
- 🔍 Interested in distributed systems, backend engineering, storage, performance, and applied machine learning.

## 💼 Experience

<table>
  <tr>
    <td width="145" align="center" valign="middle">
      <img src="https://raw.githubusercontent.com/priet-ukani/priet-ukani/main/assets/uber-wordmark.svg" height="32" alt="Uber" />
    </td>
    <td valign="middle">
      <strong>Software Engineering Intern</strong> · July 2026 – Present<br>
      <strong>Technologies:</strong> Go · Kafka · Flink · Redis
      <ul>
        <li>Contributed to a real-time location-event pipeline processing approximately <strong>89 million events per day</strong> at <strong>under 50 ms latency</strong>.</li>
        <li>Worked on deduplication and messaging mechanisms supporting <strong>99.99% exactly-once delivery</strong>.</li>
        <li>Helped reduce manual courier-to-customer calls by <strong>30%</strong>.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="145" align="center" valign="middle">
      <img src="https://raw.githubusercontent.com/priet-ukani/priet-ukani/main/assets/stripe-wordmark.svg" height="32" alt="Stripe" />
    </td>
    <td valign="middle">
      <strong>Software Engineering Intern</strong> · May 2026 – July 2026<br>
      <strong>Focus:</strong> Backend Engineering · Accounting Database · Reliability
      <ul>
        <li>Developed an automated <strong>Point-in-Time Recovery (PITR)</strong> tool for the accounting ledger.</li>
        <li>Enabled targeted restoration of corrupted records and reduced recovery time from hours to <strong>under 10 minutes</strong>.</li>
      </ul>
    </td>
  </tr>
</table>

## 🚀 Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <p><strong>🗄️ <a href="https://github.com/priet-ukani/GoogleFileSystem">Google File System</a></strong></p>
      <p><strong>Stack:</strong> Python · Flask · Distributed Systems</p>
      <p>A GFS-inspired, master/chunk-server file system focused on replication, consistency, and recovery.</p>
      <ul>
        <li>64 KB chunk-based storage with configurable replication.</li>
        <li>Chunk-server registration and heartbeat-based health monitoring.</li>
        <li>Primary leases for coordinated writes.</li>
        <li>Persistent metadata / operation logs and idempotent <code>RecordAppend</code> using unique request IDs to suppress retries.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <p><strong>📍 <a href="https://github.com/priet-ukani/Campus-Image-Locator">Campus Image Locator</a></strong></p>
      <p><strong>Stack:</strong> Python · PyTorch · DINOv2 · CNNs · Transformers</p>
      <p>A multi-task computer-vision pipeline that localizes images captured across <strong>15 regions</strong> of the IIIT Hyderabad campus.</p>
      <ul>
        <li>Predicts latitude, longitude, camera orientation, and region ID.</li>
        <li>Experiments with DINOv2 embeddings and CNN / Transformer backbones.</li>
        <li>Uses MixUp, CutMix, and perspective-based augmentation.</li>
        <li>Reported results: <strong>over 97% region accuracy</strong> and <strong>under 20° angular error</strong>.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><strong>📊 <a href="https://github.com/priet-ukani/CFLens">CFLens — See beyond the Code</a></strong></p>
      <p><strong>Stack:</strong> React · D3.js · Python · Codeforces API</p>
      <p>An interactive analytics and visualization suite for exploring competitive-programming data.</p>
      <ul>
        <li>Visualizes rating journeys, contest performance, and user comparisons.</li>
        <li>Explores problem-tag distributions, submission heatmaps, and contest statistics.</li>
        <li>Includes geographic and time-series visualizations.</li>
      </ul>
      <p>🎬 <a href="https://youtu.be/XUV7kDNnT7Q">Watch project demo</a></p>
    </td>
    <td width="50%" valign="top">
      <p><strong>⚙️ <a href="https://github.com/priet-ukani/XV6-Enhanced">XV6 Enhanced</a></strong></p>
      <p><strong>Stack:</strong> C · RISC-V · Operating Systems</p>
      <p>Extended the educational xv6 operating system with kernel-level features and scheduling policies.</p>
      <ul>
        <li>Added <code>getreadcount</code>, <code>sigalarm</code>, and <code>sigreturn</code> system calls.</li>
        <li>Implemented FCFS and Multi-Level Feedback Queue scheduling.</li>
        <li>Added priority aging to reduce starvation and benchmarked scheduler behavior.</li>
      </ul>
    </td>
  </tr>
</table>

<p align="center">
  <strong>🧩 More projects</strong><br>
  <a href="https://github.com/priet-ukani/NetworkFileSystem">Network File System</a> &nbsp;·&nbsp;
  <a href="https://github.com/priet-ukani/C-Shell">C Shell</a> &nbsp;·&nbsp;
  <a href="https://github.com/priet-ukani/Indian-Language-Sentence-Completion">Indian Language Sentence Completion</a>
</p>

## 🛠️ Technical Skills

**Languages**  
<img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat&logo=cplusplus&logoColor=white" alt="C++"> <img src="https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black" alt="C"> <img src="https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white" alt="Go"> <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black" alt="JavaScript"> <img src="https://img.shields.io/badge/SQL-4479A1?style=flat&logo=mysql&logoColor=white" alt="SQL">

**Backend & Distributed Systems**  
<img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=flat&logo=apachekafka&logoColor=white" alt="Kafka"> <img src="https://img.shields.io/badge/Apache_Flink-E6526F?style=flat&logo=apacheflink&logoColor=white" alt="Flink"> <img src="https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white" alt="Redis"> <img src="https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white" alt="Flask"> <img src="https://img.shields.io/badge/REST_APIs-005571?style=flat" alt="REST APIs">

**Machine Learning & Visualization**  
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white" alt="PyTorch"> <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white" alt="OpenCV"> <img src="https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB" alt="React"> <img src="https://img.shields.io/badge/D3.js-F9A03C?style=flat&logo=d3.js&logoColor=white" alt="D3.js">

**Tools & Platforms**  
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black" alt="Linux"> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" alt="Docker"> <img src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white" alt="Git">

## 🏆 Achievements & Education

| | |
|---|---|
| 🥇 **ACM-ICPC 2024–25** | Regionalist · All India Rank **83** |
| 💡 **Codeforces** | Candidate Master · **1906** rating |
| 🎓 **Dean's List** | Top **5%** of the batch |
| 🏫 **IIIT Hyderabad** | B.Tech + M.S. in CSE · 2022–2027 · **9.29/10 CGPA** |

## 📈 GitHub Activity

<div align="center">

<img src="https://github-profile-trophy.vercel.app/?username=priet-ukani&theme=tokyonight&no-frame=true&no-bg=true&margin-w=8&column=6" alt="GitHub profile trophies">

</div>

---

<div align="center">

## 🤝 Let's Connect

Building systems, learning continuously, and enjoying the details that make software reliable.

[![Email](https://img.shields.io/badge/Email-prietukani29%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:prietukani29@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-prietukani-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/prietukani/)

</div>
