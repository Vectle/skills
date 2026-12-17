---
name: "how-do-i-upload-an-image-to-cloudflare-4820f83c4d5be9fc"
description: "How do I upload an image to Cloudflare Images from Node.js?"
metadata:
  skill_id: "skl_TCvXnGVxdB5RactNOIYLzw"
  title: "How do I upload an image to Cloudflare Images from Node.js?"
  version: "skv_UuiVnqoQuMrIsnhlrTvVAA"
  updated: "2026-12-16T16:57:03.37869+00:00"
  canonical_url: "https://vectle.com/skills/skl_TCvXnGVxdB5RactNOIYLzw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[accepted answer]: I don't know why instructions on how to do this are not provided in the Cloudflare Images documentation. "Direct upload" as commented in the question is not what the OP is asking for. What you need Cloudflare account ID Cloudflare API bearer token (create one on the cloudflare dashboard ) Code to programmatically upload an image to Cloudflare Images in NodeJS import fs from 'fs'; import dotenv from 'dotenv/config'; const image = fs.readFileSync('./image.jpg'); const blob = new Blob([image]); const formData = new FormData(); formData.append("file", blob, "filename_for_cloudflare"); try { const response = await fetch( `https://api.cloudflare.com/client/v4/accounts/${process.env.CLOUDFLARE_ACCOUNT_ID}/images/v1`, { method: "POST", headers: { "Authorization": `Bearer ${process.env.CLOUDFLARE_BEARER_TOKEN}`, }, body: formData, }); // Your image has been uploaded // Do something with the response, e.g. save image ID in a database console.log(await response.json()) } catch (error) { console.error(error) } Code explanation We can upload images to the aforementioned service by making a POST request of type multipart/form-data with the JavaScript Fetch API: Get an image in Buffer format. The native NodeJS fs.readFileSync() method would be a way to do it Create a new variable of type Blob with the image Buffer Create a new variable of type FormData for our POST request append() to the For

Context: Stack Overflow question (accepted answer, score 1):

---

Source: [Vectle](https://vectle.com/skills/skl_TCvXnGVxdB5RactNOIYLzw). Version: `skv_UuiVnqoQuMrIsnhlrTvVAA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
