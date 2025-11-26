# ⚡ Windows Setup Guide: Run Claude Code With Gemini Models (Totally Free)

---

![Gemini & Claude](Gemini&Claude.png)


This guide shows you how to use **Claude Code** together with **Google Gemini models** for FREE on **Windows PowerShell**, using:

- ** @anthropic-ai/claude-code**  
- ** @musistudio/claude-code-router**

No Linux, no WSL — just Windows + Node.js.  
Perfect for developers, students, and AI builders. 🚀

---

## 🧩 1. Prerequisite — Check Node.js Version

Open PowerShell → run:

```powershell
node --version
If version is 18.x.x or above → ✔ OK

If it shows error → Install latest LTS from:
https://nodejs.org

Restart your PC after installation.
```

## 🔑 2. Get Your FREE Google Gemini API Key
Open: https://aistudio.google.com

Click “Get API Key”

Click “Create API Key”

Copy key (looks like AIzaSyxxxx...)

Save it for Step 5.

## 🛠 3. Install Claude Code + Router Tools
Run PowerShell as Administrator:

```powershell
npm install -g @anthropic-ai/claude-code @musistudio/claude-code-router
```

## 📁 4. Create Required Folders
PowerShell:

```powershell
mkdir $HOME/.claude-code-router
mkdir $HOME/.claude
```

## 📝 5. Create Your config.json
Windows me EOF commands nahi chalte, isliye Notepad method use karein.

Run:

```powershell
notepad $HOME/.claude-code-router/config.json
```

Paste this EXACT content:

```json
{
  "LOG": true,
  "LOG_LEVEL": "info",
  "HOST": "127.0.0.1",
  "PORT": 3456,
  "API_TIMEOUT_MS": 600000,
  "Providers": [
    {
      "name": "gemini",
      "api_base_url": "https://generativelanguage.googleapis.com/v1beta/models/",
      "api_key": "$GOOGLE_API_KEY",
      "models": [
        "gemini-2.5-flash",
        "gemini-2.0-flash"
      ],
      "transformer": {
        "use": ["gemini"]
      }
    }
  ],
  "Router": {
    "default": "gemini,gemini-2.5-flash",
    "background": "gemini,gemini-2.5-flash",
    "think": "gemini,gemini-2.5-flash",
    "longContext": "gemini,gemini-2.5-flash",
    "longContextThreshold": 60000
  }
}
```

✔ Save (Ctrl+S)
✔ Close Notepad

## 🔒 6. Set Your Google API Key (Windows Method)
PowerShell (Run as Admin):

```powershell
[System.Environment]::SetEnvironmentVariable('GOOGLE_API_KEY', 'YOUR_API_KEY_HERE', 'User')
```

Example:

```powershell
[System.Environment]::SetEnvironmentVariable('GOOGLE_API_KEY', 'AIzaSyXXXX...', 'User')
```

✔ IMPORTANT
Close PowerShell → open a NEW one.

Verify:

```powershell
echo $env:GOOGLE_API_KEY
```

If it prints your key → perfect.

## 🧪 7. Verify Installation
Run:

```powershell
claude --version
ccr version
echo $env:GOOGLE_API_KEY
```

If all respond → setup successful. 🎉

## 🚀 8. Daily Workflow
Window 1 → Start Router Server
```powershell
ccr start
```

Wait for:

```
✔ Service started successfully
```
Keep this open.

Window 2 → Start Claude Code
Go to your project folder:

```powershell
cd your-project-folder
```

Start the coding environment:

```powershell
ccr code
```

Or alternatively:

```powershell
eval "$(ccr activate)"
claude
```

## ✔ 9. Test the AI
Inside Claude Code:

```nginx
hi
```

If it replies →
**🎉 Congratulations!** FREE Claude Code + Gemini is working on Windows!

## ✨ Features Included

- Free Gemini Flash models
- Works seamlessly inside Claude Code
- No WSL required
- Stable Windows environment
- Full ENV support
- Lightweight + Fast + Clean setup

---

## 💡 Recommended Free Models
| Model	| Speed	| Quality	| Cost |
|---|---|---|---|
| gemini-2.5-flash	| ⚡ Fast	| ⭐⭐⭐⭐	| Free |
| gemini-2.0-flash	| ⚡⚡ Faster	| ⭐⭐⭐	| Free |

## ⭐ Support this Project
Consider starring the repo

Share with friends

Contribute improvements

---

<p align="center">
  <img src="https://img.shields.io/badge/Created%20By-Areeba%20Zafar-faa7cf?style=for-the-badge" />
</p>
