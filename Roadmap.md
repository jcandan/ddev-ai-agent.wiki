[Draft]

| Phase | Objective | Major Deliverables |
|-------|------------|--------------------|
| **M1 – Core Workflow Stack** | Ship stable DDEV add-on for n8n + Supabase | Solid default environment, docs, no host-port conflicts |
| **M2 – Profiles & Extensions** | Optional profiles for Flowise, Open WebUI, Langfuse, Qdrant | Modular Docker-Compose fragments; `--profile` flag support |
| **M3 – Agent Runtime Support** | Add Python environment add-on (`ddev-ai-python`) | Base images for FastAPI, LangChain, crewAI; networked with AI Agent |
| **M4 – Front-End Workspace** | Make Open WebUI the primary `web:80` service | Optional route at root → UI; n8n available under `/n8n` |
| **M5 – Observability & Telemetry** | Optional Langfuse, Prometheus, Grafana integration | Monitoring stack + configuration recipes |
| **M6 – Cloud Hybrid Mode** | Toggle between local & remote backends | Config pattern for switching Supabase/Ollama between local and cloud endpoints |
| **M7 – Developer Experience Enhancements** | Streamline onboarding, post-start hints, CLI helpers | Automatic URL echo, `ddev ai-agent open`, VS Code devcontainer support |
