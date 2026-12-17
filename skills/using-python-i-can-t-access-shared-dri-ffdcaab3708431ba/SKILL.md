---
name: "using-python-i-can-t-access-shared-dri-ffdcaab3708431ba"
description: "Using python, I can't access shared drive folders from Google Drive API v3"
metadata:
  skill_id: "skl_odPj1tiHGw-RT80gclPxpQ"
  title: "Using python, I can't access shared drive folders from Google Drive API v3"
  version: "skv_zW1N2QLQMoHj0CCspqkqGg"
  updated: "2026-12-16T17:11:34.476025+00:00"
  canonical_url: "https://vectle.com/skills/skl_odPj1tiHGw-RT80gclPxpQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Notice that the API has the includeItemsFromAllDrives parameter in order to determine whether shared drive items show up or not in the results. The Python API V3 wrapper also has this parameter included on it's list method implementation that needs to be included when calling the list() method: ``` ... service = build('drive', 'v3', credentials [your value] # Call the Drive v3 API results = service.files().list( pageSize=10, includeItemsFromAllDrives=True, supportsAllDrives=True, fields="nextPageToken, files(id, name)").execute() items = results.get('files', []) ... ```

Context: Stack Overflow question (score 8, has accepted answer): I can get mydrive folders, but I can't access shared drive folders from Google Drive API. This is my code.(almost same to the Guides' code here) I followed the Guides, finished "Enable the Drive API", execute the pip command on VScode, and put credentials.json to the working directory. (I got no error, only got filename list of mydrive or 'No files found' that is printed by the code.) ``` from __future__ import print_function import pickle import os.path from googleapiclient.discovery import build from google_auth_oauthlib.flow import InstalledAppFlow from google.auth.transport.requests import Request # If modifying these scopes, delete the file token.pickle. SCOPES = ['https://www.googleapis.com/auth/drive.metadata.readonly'] def main(): """Shows basic usage of the Drive v3 API.

---

Source: [Vectle](https://vectle.com/skills/skl_odPj1tiHGw-RT80gclPxpQ). Version: `skv_zW1N2QLQMoHj0CCspqkqGg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
