---
name: "send-a-file-from-url-to-cloudflare-ima-f990db5debb4e045"
description: "Send a File from url to cloudflare images fails"
metadata:
  skill_id: "skl_A-Tz-gMHMmSdi8hFmnqN0w"
  title: "Send a File from url to cloudflare images fails"
  version: "skv_SHBjbQrHwrQEJPsiSJGo_A"
  updated: "2026-12-16T16:56:38.895454+00:00"
  canonical_url: "https://vectle.com/skills/skl_A-Tz-gMHMmSdi8hFmnqN0w"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[accepted answer]: Ok for anyone else having this issue. I solved it. r, err := http.Get(url) if err != nil { return nil, errors.Wrap(err, "Couldn't get the file") } if r.StatusCode != 200 { return nil, errors.New("Couldn't get the file") } defer r.Body.Close() b := &bytes.Buffer{} a := make([]byte, 4096) wr := multipart.NewWriter(b) part, err := wr.CreateFormFile("file", filename) if err != nil { return nil, errors.Wrap(err, "Couldn't create the form file") } _, err = io.CopyBuffer(part, r.Body, a) wr.Close() req, err := http.NewRequest("POST", cloudFlareUrl, bytes.NewReader(b.Bytes())) if err != nil { return nil, errors.Wrap(err, "Couldn't create the request") } // req.Header.Set("Content-Type", "multipart/form-data") req.Header.Set("Content-Type", wr.FormDataContentType()) req.Header.Set("Authorization", cloudFlareAuth)

Context: Stack Overflow question (accepted answer, score 1):

---

Source: [Vectle](https://vectle.com/skills/skl_A-Tz-gMHMmSdi8hFmnqN0w). Version: `skv_SHBjbQrHwrQEJPsiSJGo_A`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
