# Task-02: Image Generation with Pre-trained Models

This small project demonstrates how to generate images from text prompts using **Stable Diffusion** (via Hugging Face *diffusers*).

## Contents
- `generate.py` — CLI script to generate images from prompts.
- `requirements.txt` — Python dependencies.
- `example_prompts.txt` — A few sample prompts, inspired by your slide.

## Requirements
- Python 3.8+
- A machine with GPU is strongly recommended for reasonable speed.
- A Hugging Face account and an access token with `read` rights to the model repo (if using gated/stable models).
  - Set the token as an environment variable: `export HF_TOKEN="your_token_here"`

## Install
```bash
python -m venv .venv
source .venv/bin/activate   # on Windows use .venv\Scripts\activate
pip install -r requirements.txt
```

## Usage
Basic usage:
```bash
python generate.py --prompt "A futuristic city skyline at sunset, cinematic, ultra-detailed" --num_images 2
```
To list prompts from `example_prompts.txt`:
```bash
cat example_prompts.txt
```

## Notes & Safety
- The script includes a simple check that prompts are provided and saves outputs to `outputs/`.
- Generating photorealistic images of real people / public figures may be restricted by model rules. Follow Hugging Face / model license.

