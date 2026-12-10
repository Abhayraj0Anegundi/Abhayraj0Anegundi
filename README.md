<p align="center">
  <img src="assets/profile-banner.png" alt="Abstract dark banner with electric-blue code and orbital waves" width="100%">
</p>

# Abhayraj Anegundi

I’m a Computer Science (IoT) student at Christ University, interested in building **software systems where applied AI has a clear, bounded role**. I work across backend services and full-stack applications, with a focus on making the workflow around an AI feature understandable and auditable.

## Selected projects

### [FLOWGRID](https://github.com/Abhayraj0Anegundi/FLOWGRID)

A distributed task execution platform built around durable queueing and independently operating workers. It provides task submission, execution tracking, retries, cancellation, failure handling, and live service monitoring through a web dashboard.


<p align="center">
  <img src="https://raw.githubusercontent.com/Abhayraj0Anegundi/FLOWGRID/main/docs/images/dashboard-overview.png" alt="FLOWGRID dashboard overview showing task metrics, recent executions and workers" width="100%">
</p>
<p align="center">
  <em>Live overview — task execution, status distribution and worker activity.</em>
</p>

<table>
  <tr>
    <td width="50%">
      <img src="https://raw.githubusercontent.com/Abhayraj0Anegundi/FLOWGRID/main/docs/images/execution-health.png" alt="FLOWGRID execution health dashboard" width="100%">
    </td>
    <td width="50%">
      <img src="https://raw.githubusercontent.com/Abhayraj0Anegundi/FLOWGRID/main/docs/images/queue-topology.png" alt="FLOWGRID queue topology and dispatcher monitoring" width="100%">
    </td>
  </tr>
  <tr>
    <td align="center"><sub>Execution health and service monitoring</sub></td>
    <td align="center"><sub>Queue topology and dispatcher status</sub></td>
  </tr>
  <tr>
    <td colspan="2">
      <img src="https://raw.githubusercontent.com/Abhayraj0Anegundi/FLOWGRID/main/docs/images/task-retry.png" alt="FLOWGRID task inspector showing retry history" width="100%">
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center"><sub>Task inspector and retry history</sub></td>
  </tr>
</table>

<p align="center">
  <a href="https://flowgrid-demo.onrender.com">
    <img src="https://flowgrid-demo.onrender.com" alt="FLOWGRID live dashboard" width="100%">
  </a>
</p>

- **Focus:** distributed task processing · durable queueing · worker coordination · retries and recovery · service health monitoring
- **Stack:** Python · FastAPI · React · TypeScript · PostgreSQL · Redis Streams
- **Explore:** [Source code](https://github.com/Abhayraj0Anegundi/FLOWGRID) · [Live dashboard](https://flowgrid-demo.onrender.com) · [API documentation](https://flowgrid-demo-api.onrender.com/docs)

<details>
  <summary>Deployment notes and limitations</summary>

  The free Render deployment runs the API, dispatcher, and worker processes within one web service because the free plan does not provide separate background worker services. They remain separate processes and can be deployed independently on infrastructure that supports that arrangement. The free PostgreSQL instance has a limited lifetime, and the free services may sleep when idle.
</details>

### [IGRUS](https://github.com/Abhayraj0Anegundi/IGRUS)

A completed, offline-first voice assistant for Windows 11, combining local language and speech components with guarded computer actions.

<p align="center">
  <img src="https://raw.githubusercontent.com/Abhayraj0Anegundi/IGRUS/main/docs/images/assistant.png" alt="IGRUS desktop assistant interface" width="100%">
</p>

- **Focus:** local-first interaction · voice input and output · permission-aware action handling
- **Stack:** Python · PySide6 · Ollama · faster-whisper · Silero · Kokoro · SQLite
- **Explore:** [Source code and documentation](https://github.com/Abhayraj0Anegundi/IGRUS)

<details>
  <summary>Project status and limitations</summary>

  The project is described as early access and not production-ready. It was developed and tried on one computer; behavior on other computers, current microphone and speaker behavior, and independent security review are not verified.
</details>

### [Payment Recovery AI](https://github.com/Abhayraj0Anegundi/payment-recovery-ai)

A payment-failure recovery prototype combining a Flask/SQLite backend with a React dashboard. It classifies failure causes, applies a fixed recovery strategy, uses Gemini for ambiguous cases and customer-facing Hinglish messages, and verifies Razorpay webhook signatures.

<p align="center">
  <img src="https://raw.githubusercontent.com/Abhayraj0Anegundi/payment-recovery-ai/main/docs/screenshots/05-dashboard-overview.png" alt="Payment Recovery AI dashboard overview" width="100%">
</p>

- **Focus:** backend workflows · bounded AI integration · audit logging · webhook verification
- **Stack:** Python · Flask · SQLite · React · JavaScript · Gemini API · Razorpay test mode
- **Explore:** [Source code](https://github.com/Abhayraj0Anegundi/payment-recovery-ai) · [Live demo](https://payment-recovery-ai.onrender.com)

<details>
  <summary>Demo scope and limitations</summary>

  Razorpay runs in test mode. Some payment links are mocks, and recovery outcomes are simulated. Any recovery-rate figures are not real-world results; this project does not demonstrate real customer transactions or financial impact.
</details>

## Technologies

**Backend:** Python · FastAPI · Flask · SQLite · PostgreSQL · Redis Streams  
**Frontend:** TypeScript · JavaScript · React · Vite · Tailwind CSS  
**AI integration:** Gemini API · Ollama · Llama 3.1  
**Voice:** faster-whisper · Silero · Kokoro  
**Payments:** Razorpay test mode

These technologies are listed because they appear in the projects above; this is not a claim of equal proficiency.

## Connect

[LinkedIn](https://www.linkedin.com/in/abhayraj-anegundi-970a72395/) · [GitHub](https://github.com/Abhayraj0Anegundi)

*Building and learning through software projects at the intersection of backend systems, applied AI, and user-facing applications.*
