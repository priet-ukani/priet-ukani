<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" alt="Priet Ukani — Building systems that scale and endure" width="100%">
</picture>

<p align="center">
  <a href="mailto:prietukani29@gmail.com"><code>email</code></a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/prietukani/"><code>linkedin</code></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/priet-ukani"><code>github</code></a>
  &nbsp;·&nbsp;
  <a href="https://codeforces.com/profile/prietukani"><code>codeforces</code></a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/identity-dark.svg">
  <img src="assets/identity-light.svg" alt="About Priet and current engineering interests" width="100%">
</picture>

## 01 / A little about me

I'm a Computer Science student at **IIIT Hyderabad**, interested in the engineering behind dependable, high-performance software. I enjoy working across the stack — from distributed systems and storage internals to machine learning applications and the interfaces that make data useful.

- **Currently:** B.Tech + M.S. in Computer Science, graduating July 2027
- **Academic record:** 9.29 / 10 CGPA · Dean's List (Top 5% of batch)
- **Experience:** Software Engineering internships at Uber and Stripe
- **Outside the editor:** ACM-ICPC Regionalist (AIR 83) · Codeforces Candidate Master (1906)

## 02 / Where I've worked

<table>
  <tr>
    <td width="150" align="center" valign="middle">
      <img src="https://raw.githubusercontent.com/priet-ukani/priet-ukani/main/assets/uber-wordmark.svg" width="104" alt="Uber">
    </td>
    <td valign="middle">
      **Software Engineering Intern** · July 2026 – Present

      <sub>Go · Kafka · Flink · Redis</sub>

      - Contributed to a real-time location-event pipeline processing approximately **89 million events per day** at **under 50 ms latency**.
      - Worked on deduplication and messaging mechanisms supporting **99.99% exactly-once delivery**.
      - Helped reduce manual courier-to-customer calls by **30%**.
    </td>
  </tr>
  <tr>
    <td width="150" align="center" valign="middle">
      <img src="https://raw.githubusercontent.com/priet-ukani/priet-ukani/main/assets/stripe-wordmark.svg" width="104" alt="Stripe">
    </td>
    <td valign="middle">
      **Software Engineering Intern** · May 2026 – July 2026

      <sub>Backend Engineering · Accounting Database · Reliability</sub>

      - Developed an automated **Point-in-Time Recovery (PITR)** tool for the accounting ledger.
      - Enabled targeted restoration of corrupted records and reduced recovery time from hours to **under 10 minutes**.
    </td>
  </tr>
</table>

## 03 / Things I've built

I like projects that make me understand a system more deeply — whether that's coordinating distributed writes, learning visual representations, or turning raw activity into something explorable.

<table>
  <tr>
    <td width="50%" valign="top">
      <p><strong>🗄️ <a href="https://github.com/priet-ukani/GoogleFileSystem">Google File System</a></strong></p>
      <sub>Python · Flask · Distributed Systems</sub>
      <p>A GFS-inspired master / chunk-server file system focused on replication, consistency, and recovery.</p>
      <ul>
        <li>Chunk-based storage with configurable replication.</li>
        <li>Heartbeat-based server monitoring and primary leases for coordinated writes.</li>
        <li>Persistent operation logs and idempotent <code>RecordAppend</code> using request IDs to suppress retries.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <p><strong>📍 <a href="https://github.com/priet-ukani/Campus-Image-Locator">Campus Image Locator</a></strong></p>
      <sub>Python · PyTorch · DINOv2 · CNNs · Transformers</sub>
      <p>A computer-vision pipeline to estimate the location and camera orientation of images from 15 IIIT Hyderabad campus regions.</p>
      <ul>
        <li>Predicts latitude, longitude, orientation, and region ID.</li>
        <li>Explores DINOv2 embeddings and CNN / Transformer backbones.</li>
        <li>Reported: over 97% region accuracy and under 20° angular error.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><strong>📊 <a href="https://github.com/priet-ukani/CFLens">CFLens</a></strong></p>
      <sub>React · D3.js · Python · Codeforces API</sub>
      <p>An interactive analytics suite for exploring competitive-programming performance and contest data.</p>
      <ul>
        <li>Rating journeys, contest performance, and user comparisons.</li>
        <li>Problem-tag distributions, submission heatmaps, and time-series visualizations.</li>
      </ul>
      <p><a href="https://youtu.be/XUV7kDNnT7Q">Watch the project demo ↗</a></p>
    </td>
    <td width="50%" valign="top">
      <p><strong>⚙️ <a href="https://github.com/priet-ukani/XV6-Enhanced">XV6 Enhanced</a></strong></p>
      <sub>C · RISC-V · Operating Systems</sub>
      <p>Kernel-level extensions to the xv6 educational operating system.</p>
      <ul>
        <li>Added <code>getreadcount</code>, <code>sigalarm</code>, and <code>sigreturn</code> system calls.</li>
        <li>Implemented FCFS and MLFQ scheduling with priority aging.</li>
      </ul>
    </td>
  </tr>
</table>

<p align="center">
  <strong>More experiments</strong><br>
  <a href="https://github.com/priet-ukani/NetworkFileSystem">Network File System</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/priet-ukani/C-Shell">C Shell</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/priet-ukani/Indian-Language-Sentence-Completion">Indian Language Sentence Completion</a>
</p>

## 04 / Tools I reach for

| Area | Technologies |
|---|---|
| **Languages** | C, C++, Go, Python, JavaScript, SQL |
| **Backend & distributed systems** | Kafka, Flink, Redis, Flask, REST APIs |
| **Machine learning & vision** | PyTorch, OpenCV, CNNs, Transformers |
| **Frontend & visualization** | React, D3.js |
| **Systems & tools** | Linux, RISC-V, Docker, Git |

## 05 / Beyond projects

- **Competitive programming** — ACM-ICPC 2024–25 Regionalist, All India Rank 83; Codeforces Candidate Master, 1906.
- **Teaching** — Teaching Assistant / mentor for Computer Programming and Data Structures & Algorithms.
- **Research** — Working on machine-learning research in chemical reaction prediction.

---

<p align="center">
  <strong>Always curious. Always building.</strong>
  <br><br>
  <a href="mailto:prietukani29@gmail.com">Say hello</a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/prietukani/">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/priet-ukani">GitHub</a>
</p>
