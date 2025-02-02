# Docker Compose Setup Guide

Dockerized FastAPI wrapper for [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) text-to-speech model

## Get Started

<details>
<summary>Quick Start (docker compose)</summary>

1. Install prerequisites, and start the service using Docker Compose (Full setup including UI):
   - Install [Docker](https://www.docker.com/products/docker-desktop/)
   - Clone the repository:
        ```bash
        git clone https://github.com/remsky/Kokoro-FastAPI.git
        cd Kokoro-FastAPI

        cd docker/gpu # OR
        # cd docker/cpu # Run this or the above
        docker compose up --build
        # if you are missing any models, run:
        # python ../scripts/download_model.py --type pth  # for GPU
        # python ../scripts/download_model.py --type onnx # for CPU
        ```

</details>