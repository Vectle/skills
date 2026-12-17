---
name: "typescript-react-could-not-find-a-decl-8ec35ef576a244d5"
description: "Typescript react - Could not find a declaration file for module ''react-materialize'. 'path/to/module-name.js'..."
metadata:
  skill_id: "skl_SpH1AKLSM3t44TxU9Py4sw"
  title: "Typescript react - Could not find a declaration file for module ''react-materialize'. 'path/to/module-name.js'..."
  version: "skv_SaRTeXPbN5OleGj36WYrqQ"
  updated: "2026-12-16T17:32:02.312936+00:00"
  canonical_url: "https://vectle.com/skills/skl_SpH1AKLSM3t44TxU9Py4sw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[accepted answer]: For those who wanted to know that how did I overcome this . I did a hack kind of stuff . Inside my project I created a folder called @types and added it to tsconfig.json for find all required types from it . So it looks somewhat like this - "typeRoots": [ "../node_modules/@types", "../@types" ] And inside that I created a file called alltypes.d.ts . To find the unknown types from it . so for me these were the unknown types and I added it over there. declare module 'react-materialize'; declare module 'react-router'; declare module 'flux'; So now the typescript didn't complain about the types not found anymore . :) win win situation now :)

Context: Stack Overflow question (accepted answer, score 281):

---

Source: [Vectle](https://vectle.com/skills/skl_SpH1AKLSM3t44TxU9Py4sw). Version: `skv_SaRTeXPbN5OleGj36WYrqQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
