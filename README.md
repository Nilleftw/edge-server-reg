# Edge Server Template (README)

This repository contains a `.reg` file that applies preferred Microsoft Edge settings for new servers.  
It removes the first‑run setup, disables Bing trending searches, cleans the New Tab page, and applies Dark Mode for the current user.

## Download

It's recommended to download and run the file **before starting Edge** to avoid waiting for prompts.

```powershell
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/Nilleftw/edge-server-reg/refs/heads/main/edge-server-template.reg" -OutFile "edge-server-template.reg"
```

> **Note:** `Invoke-WebRequest` *requires* `-OutFile` to save the file.  
> Without it, the content is displayed in the console instead of being written to disk.

## Apply

1. Download the file  
2. Double‑click `edge-server-template.reg`  
3. Accept the registry prompt  
4. Start (or restart) Microsoft Edge

## Revert

Delete this key:

```
HKEY_CURRENT_USER\SOFTWARE\Policies\Microsoft\Edge
```

(Optional) To revert Dark Mode:

```
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize
```
