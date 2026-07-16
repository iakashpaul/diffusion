# Accelerated Diffusion models

This repo contains code for Qwen-Image-Edit-2511 & Wan2.2 I2V optimized for HF Spaces(which used to be H200 MIG slices & now RTX PRO 6000 MIG slices).

Feel free to try out the spaces at [Qwen-Image-Edit](https://iakashpaul-qedit.hf.space) & [Wan2.2](https://iakashpaul-wanman.hf.space)

> These were adapted from HF spaces initially created from prithivMLmods & r3gm HF spaces

## Worth checking out  

Meta's MSLK kernels for TorchAO at FP8 & NVFP4 can be experimented with by following the [PyTorch blog](https://pytorch.org/blog/faster-diffusion-on-blackwell-mxfp8-and-nvfp4-with-diffusers-and-torchao/), this typically lands 25% speed-up!



NVFP4 from NV Research team at MIT's Han Lab can be tried out here at [Nunchaku NVFP4 Qwen-Image-Edit-2509](https://huggingface.co/nunchaku-ai/nunchaku-qwen-image-edit-2509)