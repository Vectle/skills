---
name: "how-to-download-csv-using-rest-api-92663d690ed8918a"
description: "How to download CSV using REST API?"
metadata:
  skill_id: "skl_RK1DHWocejY9S5kbTjU_KQ"
  title: "How to download CSV using REST API?"
  version: "skv_xZPKYt931enk0pWjXUiQLA"
  updated: "2026-12-16T18:32:01.271474+00:00"
  canonical_url: "https://vectle.com/skills/skl_RK1DHWocejY9S5kbTjU_KQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

The setBody method expects a Javascript object which it is then going to serialize to JSON or XML based on what the client tells it do via Accept header. In your case you want to produce your own serialized format: CSV. So instead of using the setBody method, use the stream writer interface to directly write to the response stream. ``` response.setContentType("text/csv"); response.setStatus(200); var writer = response.getStreamWriter(); writer.write('Firstname,Lastname,Username\n'); writer.write('Nikhil,vartak,niksofteng\n'); ``` etc. Note you will have to handle all the details of CSV format yourself, including properly encoding any special characters like if you want a field to contain a comma like "Nik,hil". Cheers, Silas

Context: Stack Overflow question (score 4, has accepted answer): Here's a REST API that I am trying for downloading data as CSV file. ``` (function process(/*RESTAPIRequest*/ request, /*RESTAPIResponse*/ response) { var data = '\n'; // workaround to separate [xml] start tag on first line data += 'Firstname,Lastname,Username' + '\n'; data += 'Nikhil,vartak,niksofteng' + '\n'; data += 'Unknown,person,anonymous' + '\n'; response.setHeader("Content-Disposition", "attachment;filename=Xyz.csv"); response.setContentType("text/csv"); response.setBody({'data':data}); })(request, response); ``` According to docs setBody requires a JS object and thus if I just pass data variable I get error stating that data cannot be parsed into ScriptableObject. So with the current code I get below response: ``` { "result": { "data": "\n

---

Source: [Vectle](https://vectle.com/skills/skl_RK1DHWocejY9S5kbTjU_KQ). Version: `skv_xZPKYt931enk0pWjXUiQLA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
