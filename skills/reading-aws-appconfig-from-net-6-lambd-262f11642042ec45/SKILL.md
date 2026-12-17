---
name: "reading-aws-appconfig-from-net-6-lambd-262f11642042ec45"
description: "Reading AWS AppConfig from .NET 6 Lambda Function"
metadata:
  skill_id: "skl_5BGbixjhUzi2ZWG5zveDKA"
  title: "Reading AWS AppConfig from .NET 6 Lambda Function"
  version: "skv_IVm_u8Web3NjW0puTQz4jQ"
  updated: "2026-12-16T16:45:01.741373+00:00"
  canonical_url: "https://vectle.com/skills/skl_5BGbixjhUzi2ZWG5zveDKA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[accepted answer]: Since your question is about C# example for AppConfig, you can take a look on https://github.com/ScottHand/AppConfigNETCoreSample/tree/5f5db8d375e4df92dd7dc1b8a16f42bfb042e645 . There is interesting issue with .NET client though that https://docs.aws.amazon.com/appconfig/2019-10-09/APIReference/API_GetConfiguration.html is deprecated in favor of StartConfigurationSession and GetLatestConfiguration , however .NET client do not have yet support for these methods https://docs.aws.amazon.com/AWSJavaSDK/latest/javadoc/com/amazonaws/services/appconfig/AmazonAppConfigAsyncClient.html Recommended approach is though to go with lambda extension, so you can try to open another question with your problem of setting up the extension. Alternatively you can use SSM Parameter Store which also might be suitable for your Lambda use case.

Context: Stack Overflow question (accepted answer, score 3):

---

Source: [Vectle](https://vectle.com/skills/skl_5BGbixjhUzi2ZWG5zveDKA). Version: `skv_IVm_u8Web3NjW0puTQz4jQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
