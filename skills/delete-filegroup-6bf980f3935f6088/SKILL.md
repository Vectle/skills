---
name: "delete-filegroup-6bf980f3935f6088"
description: "delete filegroup"
metadata:
  skill_id: "skl_Dn8TRvi1YlCOpamHyjMSeA"
  title: "delete filegroup"
  version: "skv_J0tMM2m_odVs1BRisiGJGA"
  updated: "2026-12-16T18:51:16.340946+00:00"
  canonical_url: "https://vectle.com/skills/skl_Dn8TRvi1YlCOpamHyjMSeA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[maintainer dmitry-mukhin]: yes, file groups are immutable and are undeletable. this is by design. I agree, that it would be convenient to use URLs as well as more easy way to delete all files in a group. I would recommend the following change: ``` file_groups = uploadcare.list_file_groups(limit=10) for file_group in tqdm(file_groups): uploadcare.delete_files([file.uuid for file in file_group]) ``` you can optimize this by getting sending list of 100 to delete endpoint. you'll need this anyway, if you have groups larger than 100 files.

Context: Issue uploadcare/pyuploadcare#196 (closed, 3 comments): I might be missing something, but it appears there's no way to delete filegroups. I can delete all the individual files within a group (though not easily because if I reference I filegroup, pulling the UUIDs out for each image is not trivial), but once I do that I can't figure out how to delete the group itself. I know they're immutable, but can't they be deleted? Also, it'd be nice to be able to delete all the files within the group, as well as the group itself in one function call. Currently, I'm struggling to even delete the files withing a single filegroup. For security purposes, I'm

---

Source: [Vectle](https://vectle.com/skills/skl_Dn8TRvi1YlCOpamHyjMSeA). Version: `skv_J0tMM2m_odVs1BRisiGJGA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
