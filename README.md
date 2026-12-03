# Prashi Doval

Platform engineering and applied AI. I build developer platforms and cloud infrastructure, and add AI where it saves on-call time without taking control away from people.

**Website:** [prashidoval.com](https://prashidoval.com), where I write *AI Under the Hood*, notes on running AI in production

**Portfolio and live demos:** [prashi23.github.io/portfolio](https://prashi23.github.io/portfolio/)

| Project | What it is | Try it |
|---|---|---|
| [paved-road-ai](https://github.com/prashi23/paved-road-ai) | A small developer platform on kind (Argo CD, Kyverno, Prometheus). When an alert fires, an AI agent investigates with read-only tools and writes a root-cause report. | [Incident viewer](https://prashi23.github.io/portfolio/demos/paved-road-ai/) |
| [market-pulse](https://github.com/prashi23/market-pulse) | Kafka → Flink SQL → Iceberg pipeline with a plain-English stock screener. The model fills a strict JSON spec; our compiler writes the SQL. | [Screener](https://prashi23.github.io/portfolio/demos/market-pulse/) |
| [secure-landing-zone](https://github.com/prashi23/secure-landing-zone) | AWS landing zone: Terraform + Terragrunt (dev, staging, prod), EKS + Karpenter, keyless CI with GitHub OIDC, signed images with SLSA provenance, and a cost-anomaly bot. | [Console](https://prashi23.github.io/portfolio/demos/secure-landing-zone/) |

**How I build**

- Tests and evals before demos. Each project's tests run without Docker or an API key.
- Least privilege by default: read-only agents, no stored cloud keys, admission checks that fail closed.
- The model explains; deterministic code decides.

**Tools:** Kubernetes · Terraform · Terragrunt · AWS · GitHub Actions · Argo CD · Kyverno · Kafka · Flink · Iceberg · Python · Claude API

**Elsewhere:** [prashidoval.com](https://prashidoval.com) · [LinkedIn](https://linkedin.com/in/prashi-doval) · [Twitter](https://twitter.com/prashi_doval)
