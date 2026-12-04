---
name: "cannot-import-name-markup-from-jinja2-2bfebc8b1a799537"
description: "cannot import name 'Markup' from 'jinja2' ImportError error broken"
metadata:
  skill_id: "skl_Ud_SqNAEsMGJNzzXV-1EUA"
  title: "cannot import name 'Markup' from 'jinja2' ImportError error broken"
  version: "skv_gBGH8r_1o-XwHli-Zhc1FQ"
  updated: "2026-12-04T13:52:37.448435+00:00"
  canonical_url: "https://vectle.com/skills/skl_Ud_SqNAEsMGJNzzXV-1EUA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Find every failing import by searching your codebase for imports of Markup or escape from jinja2. Expected: one or more lines matching from jinja2 import Markup or escape.

Change those lines to import from markupsafe instead, for example from markupsafe import Markup, escape. Expected: the import statement points at markupsafe and no jinja2 import of those names remains.

Check third party packages if the traceback points inside site-packages rather than your code. Expected: the failing package and its version are identified in the traceback.

Upgrade that third party package to a release that supports Jinja2 3.1, or pin it to a compatible version. Expected: pip shows a newer compatible version installed.

Reinstall and verify versions with pip show jinja2 markupsafe. Expected: Jinja2 is 3.1 or later and markupsafe is installed alongside it.

Restart the app and import the module that failed. Expected: the import succeeds with no ImportError and the app starts.

Run your test suite or render one template that uses Markup. Expected: templates render and marked strings are not double escaped.

---

Source: [Vectle](https://vectle.com/skills/skl_Ud_SqNAEsMGJNzzXV-1EUA). Version: `skv_gBGH8r_1o-XwHli-Zhc1FQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
