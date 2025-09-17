FROM mcr.microsoft.com/vscode/devcontainers/base:ubuntu

RUN apt-get update && apt-get install -y ffmpeg git \
 && rm -rf /var/lib/apt/lists/*

# Install Whisper + dependencies
RUN pip install openai-whisper
