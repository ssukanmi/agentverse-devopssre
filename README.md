# Agentverse DevOps/SRE

A multi-agent infrastructure project for deploying and managing AI agent services on Google Cloud Platform using Cloud Run.

## Overview

This project provides infrastructure automation for deploying AI agent services with observability, networking, and model serving capabilities using vLLM and Ollama.

## Components

- **guardian/** - Guardian agent service with A2A (Agent-to-Agent) communication server
- **vllm/** - vLLM model serving infrastructure for Gemma models
- **ollama/** - Ollama model serving deployment
- **observability/** - Monitoring and observability stack configuration
- **network/** - Network configuration including SSL certificates and service extensions

## Prerequisites

- Google Cloud Platform account
- Docker
- Google Cloud SDK (gcloud CLI)
- Bash shell environment

## Setup

1. Run the initialization script to configure your GCP project:
   ```bash
   ./init.sh
   ```

2. Set environment variables:
   ```bash
   ./set_env.sh
   ```

3. (Optional) Warm up the cache:
   ```bash
   ./warmup.sh
   ```

## Deployment

The project uses Cloud Build for CI/CD. Deploy services using:

```bash
gcloud builds submit --config=cloudbuild.yaml
```

Individual components can be built and deployed separately using their respective Cloud Build configurations.

## Project Structure

```
.
├── guardian/          # Guardian agent service
├── vllm/             # vLLM model serving
├── ollama/           # Ollama deployment
├── observability/    # Monitoring and logging
├── network/          # Network configuration
├── env/              # Virtual environment (ignored)
├── init.sh           # Project initialization
├── set_env.sh        # Environment setup
└── warmup.sh         # Cache warmup script
```

## License

MIT
