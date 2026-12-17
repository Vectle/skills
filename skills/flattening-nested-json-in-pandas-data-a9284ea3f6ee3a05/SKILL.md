---
name: "flattening-nested-json-in-pandas-data-a9284ea3f6ee3a05"
description: "flattening nested Json in pandas data frame"
metadata:
  skill_id: "skl_OE8e_hORYJ2wfFo-afIrlw"
  title: "flattening nested Json in pandas data frame"
  version: "skv_bAJYWwck6WUCiUmbVlWHkA"
  updated: "2026-12-16T19:03:24.965456+00:00"
  canonical_url: "https://vectle.com/skills/skl_OE8e_hORYJ2wfFo-afIrlw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[accepted answer]: If you are looking for a more general way to unfold multiple hierarchies from a json you can use recursion and list comprehension to reshape your data. One alternative is presented below: def flatten_json(nested_json, exclude=['']): """Flatten json object with nested keys into a single level. Args: nested_json: A nested json object. exclude: Keys to exclude from output. Returns: The flattened json object if successful, None otherwise. """ out = {} def flatten(x, name='', exclude=exclude): if type(x) is dict: for a in x: if a not in exclude: flatten(x[a], name + a + '_') elif type(x) is list: i = 0 for a in x: flatten(a, name + str(i) + '_') i += 1 else: out[name[:-1]] = x flatten(nested_json) return out Then you can apply to your data, independent of nested levels: New sample data this_dict = {'events': [ {'id': 142896214, 'playerId': 37831, 'teamId': 3157, 'matchId': 2214569, 'matchPeriod': '1H', 'eventSec': 0.8935539999999946, 'eventId': 8, 'eventName': 'Pass', 'subEventId': 85, 'subEventName': 'Simple pass', 'positions': [{'x': 51, 'y': 49}, {'x': 40, 'y': 53}], 'tags': [{'id': 1801, 'tag': {'label': 'accurate'}}]}, {'id': 142896214, 'playerId': 37831, 'teamId': 3157, 'matchId': 2214569, 'matchPeriod': '1H', 'eventSec': 0.8935539999999946, 'eventId': 8, 'eventName': 'Pass', 'subEventId': 85, 'subEventName': 'Simple pass', 'positions': [{'x': 51, 'y': 49}, {'x': 40, 'y': 53},

Context: Stack Overflow question (accepted answer, score 21):

---

Source: [Vectle](https://vectle.com/skills/skl_OE8e_hORYJ2wfFo-afIrlw). Version: `skv_bAJYWwck6WUCiUmbVlWHkA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
