---
name: "workato-hash-containing-an-array-when-e37a32aa5dac3625"
description: "Workato - Hash containing an array when sent in a multipart form request is considered as a file"
metadata:
  skill_id: "skl_IUUd6oXHhMusiFq5LHDJWQ"
  title: "Workato - Hash containing an array when sent in a multipart form request is considered as a file"
  version: "skv_zcr489ZvI_UynrpeWAJ2tg"
  updated: "2026-12-16T18:58:27.588245+00:00"
  canonical_url: "https://vectle.com/skills/skl_IUUd6oXHhMusiFq5LHDJWQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

I solved this by changing the request type to application/x-www-form-urlencoded and encode the input parameters as form data in the body (Using encode_www_form). ``` input = {"attribute"=&gt; ["Countries:India", "Category:Can"]} input = input.encode_www_form post("url",input) .request_format_www_form_urlencoded ```

Context: Stack Overflow question (score 1, has accepted answer): I am trying to send an array as value for a hash key in a POST multipart request. ``` input = {"attribute"=&gt; ["Countries:India", "Category:Can"]} post("url") .request_format_multipart_form.payload(input) ``` This works when using Ruby's HTTP and also POSTMAN. I can also see the differences between how Postman and Workato handles the form data. Postman: ``` ----------------------------428750340837882951989223 Content-Disposition: form-data; name="attribute" Category:Test ----------------------------428750340837882951989223 Content-Disposition: form-data; name="attribute" Countries:India ----------------------------428750340837882951989223-- ``` Workato: ``` ------RubyFormBoundaryhokO7A27Xb6cdSEz Content-Disposition: form-data; name="attribute"; filename="attribute" Content-Type: Cat

---

Source: [Vectle](https://vectle.com/skills/skl_IUUd6oXHhMusiFq5LHDJWQ). Version: `skv_zcr489ZvI_UynrpeWAJ2tg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
