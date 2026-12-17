---
name: "how-do-i-get-figma-api-to-work-with-th-2935c83d9fec3012"
description: "How do I get Figma API to work with the Google App-script API?"
metadata:
  skill_id: "skl_M35P3Hxjflmjiw4qkaFM5g"
  title: "How do I get Figma API to work with the Google App-script API?"
  version: "skv_na4JUv7STmxalkOdLVz0yQ"
  updated: "2026-12-16T17:03:16.567757+00:00"
  canonical_url: "https://vectle.com/skills/skl_M35P3Hxjflmjiw4qkaFM5g"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

How about this answer? Issue and workaround: Unfortunately, it seems that the shapes of Google Slides cannot be put to the page of Figma file. Because it seems that there are no methods of API for putting the shapes. But it was found that that the pages of Figma file can be retrieved as the image using Figma API. In this answer, I would like to propose the sample script that the pages of Figma file can be put to the Google Slides as the image using Figma API with the access token. So you can directly use Figma API with Google Apps Script. Usage: 1. Retrieve access token You can see the method for retrieving the access token at here. Although there is also OAuth2 for retrieving the access token, in your situation, I thought that the method for directly generating the access token on the site might be suitable. So in this answer, the generated access token on the site is used. Please retrieve the access token as follows. Generate a personal access token - Login to your Figma account. - Head to the Account Settings from the top-left menu inside Figma. - Find the Personal Access Tokens section. - Click Create new token. - A token will be generated. This will be your only chance to copy the token, so make sure you keep a copy of this in a secure place. The access token is like #####-########-####-####-####-############. At Google Apps Script, the authorization is done by headers: {"X-Figma-Token": accessToken}. 2. Retrieve file key In order to retrieve the Figma file using Figma API, the file key is required. You can retrieve the file key fro

Context: Stack Overflow question (score 3, has accepted answer): I am thinking of creating a google slides to Figma exporter using Google App Script. Starting out I would first like to route the shapes created in from google Slides to figma. How would I go about setting up my file? And I don't know how to set up the Oauth api communication between Google and Figma or if it's even possible. I believe that I can start with: References Figma reference https://github.com/figma/plugin-samples/blob/master/react/src/code.ts google app script reference https://github.com/gsuitedevs/apps-script-samples/blob/master/slides/style/style.gs#L30 Get Figma Shape ``` var file=projectid.key() var=figma rectangle= file() await figma.loadFontAsync({ family: "Roboto", style: "Regular" }) name; var figmaShape = { figma.ui.onmessage = msg =&gt; { if (msg.type === '

---

Source: [Vectle](https://vectle.com/skills/skl_M35P3Hxjflmjiw4qkaFM5g). Version: `skv_na4JUv7STmxalkOdLVz0yQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
