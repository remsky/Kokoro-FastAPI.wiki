# uv Setup Guide

Dockerized FastAPI wrapper for [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) text-to-speech model

## Get Started

<details>
<summary>Direct Run (via uv)</summary>

1. Install prerequisites ():
   - Install [astral-uv](https://docs.astral.sh/uv/)
   - Clone the repository:
        ```bash
        git clone https://github.com/remsky/Kokoro-FastAPI.git
        cd Kokoro-FastAPI

        # if you are missing any models, run:
        # python ../scripts/download_model.py --type pth  # for GPU
        # python ../scripts/download_model.py --type onnx # for CPU
        ```

        Start directly via UV (with hot-reload)
        ```bash
        ./start-cpu.sh OR
        ./start-gpu.sh
        ```

</details>