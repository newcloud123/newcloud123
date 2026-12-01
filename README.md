<div align="center">

# newcloud123

### Deep Learning & Multimodal Engineer

**Segmentation · Detection · Change Detection · Super-Resolution · LLMs · Vision-Language Models · Diffusion Models**

</div>

## About

I work on deep learning and multimodal perception — mostly around segmentation, detection, and making inference faster. Some things I've spent time on:

- **Segmentation:** semantic, instance, and panoptic segmentation; mask post-processing and inference speedups for YOLO-style models
- **Detection & recognition:** object detection, fine-grained recognition, classification
- **Image enhancement:** super-resolution and change detection
- **Generative models:** diffusion models and text-to-image generation
- **Large models:** LLMs, multimodal models, and multimodal fine-grained recognition

## Open source

I contribute to projects I actually use. Lately that's been:

- `huggingface/diffusers` — modular pipelines, variant initialization, VAE tiling
- `huggingface/peft`, `huggingface/transformers` — adapter dtype handling, CLI fixes
- `ultralytics/ultralytics` — segmentation inference and mask post-processing
- vision-language and diffusion repos where the fix is small, testable, and useful

I care about changes that reproduce on a single GPU (or CPU) without a huge checkpoint or a stack of new dependencies.

## Currently

- Digging into segmentation inference bottlenecks and mask post-processing
- Reading up on VLA models and multimodal fine-grained recognition
- Filing fixes where a regression test actually fails before the change

## Stack

Python · PyTorch · CUDA · Hugging Face · Ultralytics · PaddlePaddle

## Contact

GitHub: [@newcloud123](https://github.com/newcloud123)
