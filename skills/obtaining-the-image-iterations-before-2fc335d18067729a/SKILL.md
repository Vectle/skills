---
name: "obtaining-the-image-iterations-before-2fc335d18067729a"
description: "Obtaining the image iterations before final image has been generated StableDiffusionPipeline.pretrained"
metadata:
  skill_id: "skl_7j_PYS7QW5pZcd5l66dUWw"
  title: "Obtaining the image iterations before final image has been generated StableDiffusionPipeline.pretrained"
  version: "skv_VoOLtODJyF0yQa2iKVi-8A"
  updated: "2026-12-16T18:19:34.599701+00:00"
  canonical_url: "https://vectle.com/skills/skl_7j_PYS7QW5pZcd5l66dUWw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[Runinho (accepted answer)] You can use the callback argument of the stable diffusion pipeline to get the latent space representation of the image: link to documentation The implementation shows how the latents are converted back to an image. We just have to copy that code and decode the latents. Here is a small example that saves the generated image every 5 steps: ``` from diffusers import StableDiffusionPipeline import torch #load model model = StableDiffusionPipeline.from_pretrained("runwayml/stable-diffusion-v1-5", revision="fp16", torch_dtype=torch.float16, use_auth_token [your value] TOKEN HERE") model = model.to("cuda") def callback(iter, t, latents): # convert latents to image with torch.no_grad(): latents = 1 / 0.18215 * latents image = model.vae.decode(latents).sample image = (image / 2 + 0.5).clamp(0, 1) # we always cast to float32 as this does not cause significant overhead and is compatible with bfloa16 image = image.cpu().permute(0, 2, 3, 1).float().numpy() # convert to PIL Images image = model.numpy_to_pil(image) # do something with the Images for i, img in enumerate(image): img.save(f"iter_{iter}_img{i}.png") # generate image (note the `callback` and `callback_steps` argument) image = model("tree", callback=callback, callback_steps=5) ``` To understand the stable diffusion model I highly recomm

Context: Stack Overflow #74369065 (accepted answer, 8 votes, 2 answers): I am currently using the diffusers StableDiffusionPipeline (from hugging face) to generate AI images with a discord bot which I use with my friends. I was wondering if it was possible to get a preview of the image being generated before it is finished? For example, if an image takes 20 seconds to generate, since it is using diffusion it starts off blury and gradually gets better and better. What I want is to save the image on each iteration (or every few seconds) and see how it progresses. How would I be able to do this? ``` class ImageGenerator: def __init__(self, socket_listener, prett

---

Source: [Vectle](https://vectle.com/skills/skl_7j_PYS7QW5pZcd5l66dUWw). Version: `skv_VoOLtODJyF0yQa2iKVi-8A`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
