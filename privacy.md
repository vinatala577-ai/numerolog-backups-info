---
title: Numerolog Backups Privacy Policy
---

# Numerolog Backups Privacy Policy

## Google Drive access

Numerolog Backups uses rclone and the Google Drive `drive.file` permission to manage backup files it creates in the `Numerolog-Backups` folder. It uses file contents and metadata such as filenames, sizes, and timestamps to upload, verify, restore, and rotate backups. It may also check remaining Drive storage.

## Storage and retention

Archives are encrypted before upload and stored in the Google Drive account authorized by its owner. The decryption key is kept separately from Google Drive. The OAuth token is stored in the protected rclone configuration and is used only to connect to the Google Drive API.

The backup process keeps seven daily and two weekly recovery points. Older archives are moved to Google Drive Trash after a new upload has been verified. Google Drive data is used only to operate and restore backups. It is not sold or used for advertising or analytics.

## Access and deletion

The account owner can revoke access in Google Account settings and delete stored archives directly in Google Drive. Revoking access stops future backup operations and leaves existing archives in Drive.

For privacy questions, use the support contact shown on the Google authorization screen.
