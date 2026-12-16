<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
    <img src="assets/hero-dark.svg" width="100%" alt="Sharif Waqas — AI systems engineer. A mathematical attractor illustrates chaos becoming clarity.">
  </picture>
</p>

<p align="center">
  <a href="https://sharifwaqas.vercel.app"><b>Portfolio ↗</b></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://www.usesafestep.com/">Live project ↗</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://www.linkedin.com/in/muhammad-sharif-77494139b/">LinkedIn ↗</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="mailto:shaarif.1031@gmail.com">Email ↗</a>
</p>

---

### A little about me

I'm a **Computer Science & Mathematics sophomore at the University of Southern Mississippi**, focused on becoming an **AI Systems Engineer**. I like building things that are both technically interesting and genuinely useful.

My work sits at the intersection of **AI systems, backend infrastructure, reliability, and distributed systems**. I'm especially interested in building the engineering around intelligent applications: model orchestration, validation, observability, data pipelines, and resilient APIs.

**Right now:** building distributed systems in Go, contributing to open source, and seeking **Summer 2027 internships in AI systems, infrastructure, and backend engineering**.

### Selected work

<table>
  <tr>
    <td width="39%" valign="middle">
      <a href="https://www.usesafestep.com/"><img src="assets/safestep.png" width="100%" alt="SafeStep application preview"></a>
    </td>
    <td valign="top">
      <h3>01 / <a href="https://github.com/SharifWaqas/safestep">SafeStep ↗</a></h3>
      <p><b>Helping people make sense of suspicious digital content.</b></p>
      <p>An AI-assisted safety platform that interprets screenshots, explains warning signs, and turns risk assessments into actionable guidance. Built with a layered backend, session authentication, cloud object storage, and application-level risk scoring.</p>
      <p><code>Python</code> <code>FastAPI</code> <code>PostgreSQL</code> <code>Next.js</code> <code>AI</code></p>
      <p><a href="https://www.usesafestep.com/">Try the app →</a> &nbsp;·&nbsp; <a href="https://github.com/SharifWaqas/safestep">Explore the code →</a></p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="39%" valign="middle">
      <a href="https://github.com/SharifWaqas/log-analytics-backend"><img src="assets/log-engine.png" width="100%" alt="Log Analytics Engine overview"></a>
    </td>
    <td valign="top">
      <h3>02 / <a href="https://github.com/SharifWaqas/log-analytics-backend">Log Analytics Engine ↗</a></h3>
      <p><b>Instrumenting the systems behind the product.</b></p>
      <p>A queue-based ingestion and analytics backend with background workers, batched PostgreSQL writes, retry handling, and latency observability. It also processes structured telemetry from SafeStep.</p>
      <p><b>921.43 logs/sec</b> peak in a local concurrent-sender benchmark, about <b>20×</b> the measured baseline (not a production throughput claim).</p>
      <p><code>Python</code> <code>FastAPI</code> <code>Queues</code> <code>PostgreSQL</code> <code>Docker</code></p>
      <p><a href="https://github.com/SharifWaqas/log-analytics-backend">Architecture & benchmarks →</a></p>
    </td>
  </tr>
</table>


<table>
  <tr>
    <td width="39%" valign="middle">
      <a href="https://github.com/SharifWaqas/hexadepth-backend"><img src="assets/hexadepth.svg" width="100%" alt="HexaDepth priority-first sonar data visualization"></a>
    </td>
    <td valign="top">
      <h3>03 / <a href="https://github.com/SharifWaqas/hexadepth-backend">HexaDepth ↗</a></h3>
      <p><b>🏆 VOXO Hackathon — Blue Economy Stream Winner</b></p>
      <p>A bandwidth-aware sonar transmission prototype that prioritizes compact object-region metadata, a low-resolution scene overview, and targeted detail crops before the full image. Built a FastAPI backend with 64-byte packet frames, CRC-16 checks, receiver reassembly, optional SHA-256-verified lossless recovery, and a browser demo. Supports optional YOLO11n sonar detection with separately installed model weights.</p>
      <p><i>Transfer times are software simulations; no underwater acoustic hardware was tested.</i></p>
      <p><code>Python</code> <code>FastAPI</code> <code>Sonar</code> <code>Packetization</code> <code>Computer Vision</code></p>
      <p><a href="https://github.com/SharifWaqas/hexadepth-backend">Explore the code & demo →</a></p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="39%" valign="middle">
      <a href="https://github.com/SharifWaqas/AtlasEngine/blob/main/docs/benchmarks.md"><img src="assets/atlasengine.svg" width="100%" alt="Scheduling simulation with mixed worker capabilities. Optimal matching assigned all 32 jobs in round one. FIFO and greedy each assigned 16."></a>
    </td>
    <td valign="top">
      <h3>04 / <a href="https://github.com/SharifWaqas/AtlasEngine">AtlasEngine ↗</a></h3>
      <p><b>What happens when a worker crashes mid-job?</b></p>
      <p>I built a distributed job queue in Go and PostgreSQL for hashing and batched CPU inference. The scheduler matches jobs to workers by workload and memory. If a worker stops renewing its lease, another can retry the job without a late result overwriting the new one.</p>
      <p>In a local load test with three workers and client concurrency of 16, AtlasEngine completed <b>100/100 jobs</b> at <b>96.55 jobs/sec</b> with <b>359 ms p95 completion latency</b>.</p>
      <p><code>Go</code> <code>PostgreSQL</code> <code>Docker Compose</code> <code>Prometheus</code> <code>Grafana</code></p>
      <p><a href="https://github.com/SharifWaqas/AtlasEngine">Explore the code →</a> &nbsp;·&nbsp; <a href="https://github.com/SharifWaqas/AtlasEngine/blob/main/docs/benchmarks.md">See benchmarks →</a></p>
    </td>
  </tr>
</table>

### Open source

**[pytest · PR #15157](https://github.com/pytest-dev/pytest/pull/15157)** — Proposed a fix for string-based `monkeypatch.setattr` / `delattr` resolution when a cached submodule is missing its parent-package attribute. Added regression coverage for both operations and undo behavior.

### Tools I reach for

| | |
| :-- | :-- |
| **Languages** | Python · C++ · SQL · Go |
| **Backend & data** | FastAPI · REST APIs · PostgreSQL · SQLAlchemy |
| **Infrastructure** | Docker · Git · GitHub · distributed job queues · Prometheus · Grafana |
| **AI systems** | Multimodal model integration · provider fallback · structured output validation · deterministic risk logic |
| **Exploring next** | AI infrastructure · reliability engineering |

---

<p align="center">
  <b>Curiosity → experiments → useful software.</b>
  <br>
  <sub>Interested in collaborating on AI systems, infrastructure, and applied-AI projects.</sub>
</p>
