<!-- CENTERED HEADER -->
<div align="center">
  <table>
    <tr>
      <td style="border: none;">
        <img src="https://github.com/user-attachments/assets/2e8fbac4-2ea9-4b9c-899c-a61d1aa47721" width="90" height="90" alt="iridium" />
      </td>
      <td style="border: none; vertical-align: middle; padding-left: 10px;">
        <h1>Iridium</h1>
      </td>
    </tr>
  </table>
  <p><b>Systems Research & Developer Infrastructure Lab.</b></p>
  
  <p>
    <a href="https://linkedin.com/company/iridium-tech">LinkedIn</a> •
    <a href="#projects">Projects</a>
  </p>
</div>

---

### The Mission

> "Software engineering should be treated like racing. Performance should be quantified and measured. Iteration for better (lap) times is the only path to success."

**Iridium** is a research lab dedicated to building high-reliability, high-performance primitives for modern infrastructure. We do not believe in opaque wrappers or inefficient abstraction layers. We believe in total insight, zero-copy architecture, and measuring everything down to the millisecond.

### Core Philosophy

*   **Quantified Performance:** If you can't measure it, you can't optimize it. We treat latency like drag—it must be eliminated.
*   **Infrastructure as Code:** Everything is declarative. If it works on a machine, it must work in production.
*   **Rust First:** We prioritize memory safety and fearlessly fast concurrency.

---

### Current Projects

#### [Slipstream](https://github.com/iridium-tech/slipstream)
> *The LLL Semantic Router.*

Most developers burn 80% of their compute budget on tasks a micro-model could handle. **Slipstream** automates model arbitrage at the infrastructure layer.

*   **Stateless Classification:** 500ms cap on prompt complexity analysis.
*   **Zero-Copy Routing:** Rust + Axum + Tokio ensuring <15% overhead.
*   **Smart Wiring:** Routes logic to `Claude Opus 4.6` and boilerplate to `DeepSeek V3.2`.
*   **Request Hedging:** Automatic failover on 429/500 errors.

---

### The Stack

| Domain | Technology |
| :--- | :--- |
| **Core Systems** | Rust, Tokio, Axum |
| **Infrastructure** | Terraform, Nix |
| **Cloud** | AWS Bedrock, Heterogeneous GPU Clusters |
| **Observability** | Prometheus, Grafana |

---

<div align="center">
  <sub>Researching the future of performance. <br> Copyright © 2026 Iridium. All Rights Reserved.</sub>
</div>
