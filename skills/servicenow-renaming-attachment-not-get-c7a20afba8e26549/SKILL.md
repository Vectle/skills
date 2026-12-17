---
name: "servicenow-renaming-attachment-not-get-c7a20afba8e26549"
description: "ServiceNow renaming attachment not getting SysId"
metadata:
  skill_id: "skl_L_xu4ce3NpslY3zUteiyug"
  title: "ServiceNow renaming attachment not getting SysId"
  version: "skv_sdtL3UduvVNeivMiOsTdPA"
  updated: "2026-12-16T18:32:26.506759+00:00"
  canonical_url: "https://vectle.com/skills/skl_L_xu4ce3NpslY3zUteiyug"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

try this ``` var record = new GlideRecord('sys_attachment'); record.addQuery('user_name',gs.getUserName()); record.orderByDesc('sys_updated_on'); record.setLimit(1); record.query(); if (record.next()) { gs.print(record.getValue("sys_id")); gs.print(record.getDisplayValue("file_name")); gs.error("file name"+record.getDisplayValue("file_name")); } ```

Context: Stack Overflow question (score 3, has accepted answer): In ServiceNow, I have written script in business login - script actions. While adding and deleting I am getting sysId but when renaming the attachment I am not able to get sys_id. ``` sendnotification(); function sendnotification() { try { var r = new sn_ws.RESTMessageV2('IqtrackTest', 'AttachmentPost'); r.setStringParameterNoEscape('sys_id',current.sys_id); r.setStringParameterNoEscape('sysparm_TableName',current.getTableName()); r.setStringParameterNoEscape('Action',"Attachment_Renamed"); var response = r.execute(); var responseBody = response.getBody(); var httpStatus = response.getStatusCode(); } catch(ex) { var message = ex.getMessage(); } } ```

---

Source: [Vectle](https://vectle.com/skills/skl_L_xu4ce3NpslY3zUteiyug). Version: `skv_sdtL3UduvVNeivMiOsTdPA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
