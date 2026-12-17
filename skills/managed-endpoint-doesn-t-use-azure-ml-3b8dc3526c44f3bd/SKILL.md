---
name: "managed-endpoint-doesn-t-use-azure-ml-3b8dc3526c44f3bd"
description: "Managed endpoint doesn't use Azure ML connections (private pip) when building image"
metadata:
  skill_id: "skl_UyIq8QKINqEymIvcK2scLA"
  title: "Managed endpoint doesn't use Azure ML connections (private pip) when building image"
  version: "skv_ZqRzudn8TlPC0xs94-AGvQ"
  updated: "2026-12-16T16:47:19.266946+00:00"
  canonical_url: "https://vectle.com/skills/skl_UyIq8QKINqEymIvcK2scLA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[maintainer santiagxf]: @thomasfrederikhoeck this feature is now in private preview in AzureML using a capability called Packages. You can test it out by signing up here: [https://aka.ms/AzureML/ModelPackages ](https://aka.ms/AzureML/ModelPackages)

Context: Issue Azure/azure-sdk-for-python#22441 (closed, 48 comments): - **Package Name**: azureml-mlflow - **Package Version**: 1.37.0 - **Operating System**: Windows - **Python Version**: 3.8.11 **Describe the bug** When using private pip feeds it is possible to set up a connection (token) which is shared across the Azure ML Studio. This works for creating an environment for training the model. If the model is saved in the MLFLOW format it also works when using an Azure Container Instance for creating a realtime endpoint very easily. But when trying to use the managed endpoint the token is not used. **To Reproduce** When using private pip feeds i

---

Source: [Vectle](https://vectle.com/skills/skl_UyIq8QKINqEymIvcK2scLA). Version: `skv_ZqRzudn8TlPC0xs94-AGvQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
