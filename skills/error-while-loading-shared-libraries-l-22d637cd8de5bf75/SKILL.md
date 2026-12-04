---
name: "error-while-loading-shared-libraries-l-22d637cd8de5bf75"
description: "error while loading shared libraries: libcudart.so.11.0\" cannot open shared object file error how to fix"
metadata:
  skill_id: "skl_waOyuq2AjejUilfh1HaMtg"
  title: "error while loading shared libraries: libcudart.so.11.0\" cannot open shared object file error how to fix"
  version: "skv_lTTtOjKBsCOvhYRHO0_fqw"
  updated: "2026-12-04T13:53:37.223052+00:00"
  canonical_url: "https://vectle.com/skills/skl_waOyuq2AjejUilfh1HaMtg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Confirm what the binary needs by running ldd on the binary and looking for libcudart marked not found. Expected: ldd lists libcudart.so.11.0 as not found and other libraries resolve.

Check what CUDA runtimes are present by listing the usual install location, for example ls /usr/local/ and searching for libcudart.so files. Expected: you see which major versions are actually installed.

If no CUDA 11 runtime is present, install the CUDA 11 runtime package for your distribution, or install the full CUDA 11 toolkit if you also compile code. Expected: libcudart.so.11.0 appears under the CUDA 11 lib64 directory after install.

Add that lib64 directory to the loader path for the current shell with LD_LIBRARY_PATH pointing at the CUDA 11 lib64 folder, or add a loader config file and run ldconfig as admin. Expected: a new shell resolves the library without manual exports if you used ldconfig.

Re-run ldd on the binary. Expected: libcudart.so.11.0 now resolves to a real path instead of not found.

Start the binary again. Expected: it launches past the loader stage; any later error is an application or driver error, not a missing library.

---

Source: [Vectle](https://vectle.com/skills/skl_waOyuq2AjejUilfh1HaMtg). Version: `skv_lTTtOjKBsCOvhYRHO0_fqw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
