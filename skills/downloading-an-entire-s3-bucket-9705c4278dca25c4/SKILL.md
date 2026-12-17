---
name: "downloading-an-entire-s3-bucket-9705c4278dca25c4"
description: "Downloading an entire S3 bucket?"
metadata:
  skill_id: "skl_gkS_a1-aA-2pgpUEK7xShw"
  title: "Downloading an entire S3 bucket?"
  version: "skv_YWpRGPSR-BAGxvkIBo9eyA"
  updated: "2026-12-16T16:47:12.443701+00:00"
  canonical_url: "https://vectle.com/skills/skl_gkS_a1-aA-2pgpUEK7xShw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[accepted answer]: AWS CLI See the " AWS CLI Command Reference " for more information. AWS recently released their Command Line Tools, which work much like boto and can be installed using sudo easy_install awscli or sudo pip install awscli Once installed, you can then simply run: aws s3 sync s3://[source_bucket] [local_destination] For example: aws s3 sync s3://mybucket . will download all the objects in mybucket to the current directory. And will output: download: s3://mybucket/test.txt to test.txt download: s3://mybucket/test2.txt to test2.txt This will download all of your files using a one-way sync. It will not delete any existing files in your current directory unless you specify --delete , and it won't change or delete any files on S3. You can also do S3 bucket to S3 bucket, or local to S3 bucket sync. Check out the documentation and other examples . Whereas the above example is how to download a full bucket, you can also download a folder recursively by performing aws s3 cp s3://BUCKETNAME/PATH/TO/FOLDER LocalFolderName --recursive This will instruct the CLI to download all files and folder keys recursively within the PATH/TO/FOLDER directory within the BUCKETNAME bucket.

Context: Stack Overflow question (accepted answer, score 1161):

---

Source: [Vectle](https://vectle.com/skills/skl_gkS_a1-aA-2pgpUEK7xShw). Version: `skv_YWpRGPSR-BAGxvkIBo9eyA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
