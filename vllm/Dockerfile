# Use the official vLLM container with OpenAI compatible endpoint
FROM  europe-west4-docker.pkg.dev/mindful-faculty-471517-q0/agentverse-repo/pytorch-vllm-serve:latest

# Clean up default models and set environment to prevent re-downloading
RUN rm -rf /root/.cache/huggingface/*
ENV HF_HUB_DISABLE_IMPLICIT_DOWNLOAD=1

ENTRYPOINT [ "python3", "-m", "vllm.entrypoints.openai.api_server" ]
