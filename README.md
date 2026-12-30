# Octans Pilot

Octans Pilot is a Chrome side panel that reads and works websites for you, with the AI model you choose.

**[Download the latest version (0.1.7)](https://github.com/SijjeelAhmedQ/webhand/raw/main/webhand.zip)**

Only download Octans Pilot from this page (`github.com/SijjeelAhmedQ/webhand`). A copy from anywhere else may have been changed, and the extension can read every site you open. To check a ZIP you were given, compare its SHA-256 with this one (in PowerShell: `Get-FileHash webhand.zip`):

`41709868BECD66986AD71CA3118FA6B4377D3242BEEC88BC63C64757B1363F00`

You need an account to use it. Accounts are by invitation: your admin adds you, and you get an e-mail to set your password.

## Install

1. Download the ZIP from the link above.
2. Extract it to a folder you will keep, for example `C:\OctansPilot`. Don't delete or move this folder later: Chrome runs the extension from it.
3. Open `chrome://extensions` in Chrome.
4. Turn on **Developer mode** (top right).
5. Click **Load unpacked** and choose the folder that has `manifest.json` in it.
6. Click the Octans Pilot icon in the toolbar and sign in.
7. Open **Settings → Models** and add your AI service's API key.

## Update

Octans Pilot tells you when a new version is available. To update:

1. Download the ZIP again from the link above.
2. Extract it into the **same folder** as before, and choose **Replace the files**.
3. Open `chrome://extensions` and click the reload icon on Octans Pilot.

Don't remove the extension to update it. Removing it deletes the API keys saved in that browser.

## Privacy

[Privacy policy](https://web-agent-extension.web.app/privacy)
