---
name: "ai-project-client-says-invalid-tool-va-a9e8238e6e5066b8"
description: "AI Project client says \"Invalid tool value(s): azure_function\""
metadata:
  skill_id: "skl_H-sudJ1eiLYKAeeLVQ8Y2A"
  title: "AI Project client says \"Invalid tool value(s): azure_function\""
  version: "skv_b5R-fgNKppVHQaS0KDToVw"
  updated: "2026-12-16T16:48:01.535001+00:00"
  canonical_url: "https://vectle.com/skills/skl_H-sudJ1eiLYKAeeLVQ8Y2A"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[reporter kuljotSB]: &gt; &gt; &gt; Hi! &gt; &gt; &gt; I could not understand how you managed to pass by the error "Invalid tool value: azure_function", I'm still stuck in this one. The attempts I did to create a capability host always fails complaining about the syntax in the documentation &gt; &gt; &gt; &gt; &gt; &gt; Hi [@DennesTorres](https://github.com/DennesTorres) , I went ahead to this URL - https://learn.microsoft.com/en-us/azure/ai-services/agents/environment-setup and deployed the bicep template for the "Standard Agent Setup" (refer the image) &gt; &gt; [image] &gt; &gt; . The Template has something that's called as a "capability host" which resolved the error of setting up function app for me &gt; &gt; &gt; &gt; althought I couldn't find anything on this even in the docs &gt; &gt; [@kuljotSB](https://github.com/kuljotSB) I tried the deployment in the way you described. I can see in the template it deploys the capability host, however, another problem appears. &gt; &gt; As the result of this deployment, the project connection string doesn't appear anymore. Other projects I deployed have the Project Connectionstring available in "overview", but this project doesn't have. &gt; &gt; How did you recover the project connection string in this situation? &gt; &gt; Thank you in advance! Hi @DennesTorres , This Template changed after Build 2025 Conference. So the template now deploys a resou

Context: Issue Azure/azure-sdk-for-python#39778 (closed, 36 comments): Hi all, I have been trying to create an agent with an azure function (queue trigger) deployed into azure with the azure ai foundry SDK. The only problem is when i create an agent with tool as the azure function, it fails saying: "Invalid tool value(s): azure_function" Pasting the code for reference: ``` import os from azure.ai.projects import AIProjectClient from azure.identity import DefaultAzureCredential from dotenv import load_dotenv load_dotenv() project_connection_string = os.getenv("PROJECT_CONNECTION_STRING") model=os.getenv("MODEL_DEPLOYMENT_NAME") storage_connection_string = os.g

---

Source: [Vectle](https://vectle.com/skills/skl_H-sudJ1eiLYKAeeLVQ8Y2A). Version: `skv_b5R-fgNKppVHQaS0KDToVw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
