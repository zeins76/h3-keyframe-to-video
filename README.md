# Keyframes to video with MiniMax H3 (ComfyUI)

Give it a few still images in story order. It animates the way from one image to the next, so the clips join up into one continuous video.

This is the setup behind **One Acorn a Day**, a 69-second felt and paper short about an old woman and a squirrel.

No custom nodes needed. Everything here is built into ComfyUI.

## What's in here

- `h3-keyframe-to-video.json` - start here: 3 images, 2 shots
- `images/` - example images for the starter workflow
- `full-film/one-acorn-a-day.json` - all 11 shots of the film, with the real prompts, lengths and seeds
- `full-film/images/` - the 15 keyframes used in the film

## 1. Update ComfyUI

Get it here: https://github.com/Comfy-Org/ComfyUI

Tested on version **0.50.0**. If you see red nodes, update ComfyUI first.

## 2. Download the models

About 38 GB, plus the optional LoRA. All files come from https://huggingface.co/Comfy-Org/MiniMax-H3

| File | Size | Put it in |
| --- | --- | --- |
| [minimax_h3_fl2va_pruned_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors) | 19.5 GB | `ComfyUI/models/diffusion_models/` |
| [qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors) | 14.6 GB | `ComfyUI/models/text_encoders/` |
| [minimax_h3_video_vae_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_int8_convrot.safetensors) | 2.8 GB | `ComfyUI/models/vae/` |
| [minimax_h3_audio_vae_fp32.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors) | 0.6 GB | `ComfyUI/models/vae/` |
| [minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/loras/minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16.safetensors) | optional, for fast tests | `ComfyUI/models/loras/` |

Or from a terminal:

```bash
pip install -U huggingface_hub

hf download Comfy-Org/MiniMax-H3 \
  diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors \
  text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors \
  vae/minimax_h3_video_vae_int8_convrot.safetensors \
  vae/minimax_h3_audio_vae_fp32.safetensors \
  loras/minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16.safetensors \
  --local-dir ComfyUI/models
```

Run it from the folder that contains `ComfyUI`. The files land in the right subfolders. Restart ComfyUI afterwards.

## 3. Run the example

1. Copy the files from `images/` into `ComfyUI/input/`.
2. Drag `h3-keyframe-to-video.json` onto the ComfyUI window.
3. Press **Run**.

The videos are saved in `ComfyUI/output/h3/`.

## 4. Use your own images

**The brown nodes are the ones you change.** Leave the rest alone.

1. In **YOUR IMAGES**, click *choose file to upload* on IMAGE 1, 2 and 3 and load yours in story order.
2. In each **SHOT** node, rewrite the prompt so it describes what happens between the two images.
3. Set the length of each shot (see below).
4. Press **Run**.

The image chain works like this:

- Shot 1 = image 1 to image 2
- Shot 2 = image 2 to image 3

Because both shots share image 2, the cut between them is hard to notice.

Images of any size load fine. The FIT nodes crop them from the centre, so keep important things away from the edges, or make your images 1344 x 768 to begin with.

**No end image?** Disconnect `last_frame`. The shot then starts from your image and moves freely.

## 5. Settings

**Shot length** (`length` in the SHOT node, 24 frames per second)

- 124 = 5.2 seconds
- 141 = 5.9 seconds
- 175 = 7.3 seconds
- 243 = 10.1 seconds
- 362 = 15.1 seconds

Other numbers get rounded up to the next one the model accepts. Stay between 124 and 362.

**Fast test or final render**

- Fast test: turn TURBO LORA on (select it, Ctrl+B), STEPS 8, WIDTH 896, HEIGHT 512
- Final: turn TURBO LORA off (Ctrl+B again), STEPS 20, WIDTH 1344, HEIGHT 768

**Vertical video:** swap WIDTH and HEIGHT, and use vertical images. I haven't tested this one.

**A different take:** change the number in the SEED node.

## 6. Add more shots

1. Select every node in SHOT 2, press Ctrl+C, then **Ctrl+Shift+V**. The Shift keeps the model wires connected.
2. Copy an IMAGE and its FIT node the same way, and load your next image.
3. Connect the previous image's FIT node to `first_frame` and the new one to `last_frame`.
4. Change the filename in the new RESULT node, for example `h3/shot03`.

## 7. Join the clips

Any video editor works. With ffmpeg, make a `list.txt` next to the clips:

```
file 'shot01_00001_.mp4'
file 'shot02_00001_.mp4'
```

Then run:

```bash
ffmpeg -f concat -safe 0 -i list.txt -c copy film.mp4
```

H3 also generates sound for every clip. For the film I dropped it, because it had small clicks in it, and used piano instead.

## Prompt tips that saved me re-renders

- **Write a timeline.** `[0s-1.4s] she looks up. [1.4s-3s] the squirrel hops in.` Make it end at the length of the shot.
- **Refer to the images** as `<Picture 1>` (start) and `<Picture 2>` (end). Finish with "matching <Picture 2>".
- **Say how many there are.** "Exactly one squirrel" stops extra ones from showing up.
- **Lock the camera in words** if you want it still: "Static locked camera for the whole shot."
- **Keep the background identical** in all your images. If the bench moves between two images, it will slide in the video.
- **Fix the image, not the prompt.** One badly patched tree trunk in a keyframe became tree stumps. An acorn left in the wrong frame turned into green goo. Cleaning up the image solved both.
- **Too much change in one shot looks messy.** Add one more image in the middle and split it into two shots.

## Speed

On one RTX 5090 (32 GB):

- Fast tests: 17 clips in about 14 minutes
- Final quality: all 11 shots of the film in about 1 hour 13 minutes

I haven't tried it on smaller cards.

## Problems

- **"Value not in list" on a model:** the file is in the wrong folder or renamed. Move it, then press R in ComfyUI.
- **LoadImage is red:** the example images aren't in `ComfyUI/input/` yet.
- **Out of memory:** go down to 896 x 512 or use a shorter length.
- **LoRA error but you don't have it:** keep TURBO LORA bypassed (purple).

## Licences

- MiniMax H3 has its own licence, and it does **not** cover use in the US, EU, UK or South Korea without separate permission from MiniMax. It also asks you to say publicly shared results are AI-generated. Read it before you use this: https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE
- The turbo LoRA is by lightx2v: https://huggingface.co/lightx2v/Minimax-h3-Turbo
- The piano in the film is the upright from VSCO 2 Community Edition (CC0): https://github.com/sgossner/VSCO-2-CE
- No model files are included in this download.
