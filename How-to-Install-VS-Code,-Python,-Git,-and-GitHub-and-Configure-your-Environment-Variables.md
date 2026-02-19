# 🧰 Developer Environment Setup (Windows)

This guide walks you through installing:

* VS Code
* Python
* Git
* GitHub account
* Environment Variables configuration

---

# Installing VS Code

1. Get the installer from the official page:
   👉 [https://code.visualstudio.com/](https://code.visualstudio.com/)

   For this guide, use **Stable Build for Windows (x64)** unless your system requires otherwise.

![](https://github.com/kingd0mz/install-python-wiki/blob/main/vscode.png)

2. Run the installer.

   ✅ Keep all defaults
   ✅ Recommended: check these options when prompted:

   * ✔ Add to PATH
   * ✔ Register Code as editor for supported file types
   * ✔ Add "Open with Code" to context menu

3. Open VS Code to verify installation.

---

# Installing Git (REQUIRED for GitHub)

## Step 1 — Download Git

1. Go to:
   👉 [https://git-scm.com/download/win](https://git-scm.com/download/win)

2. Download the latest Windows installer.

---

## Step 2 — Install Git

Run the installer and:

✅ Keep **default settings** for most steps
✅ IMPORTANT when prompted:

* ✔ Select **Git from the command line and also from 3rd-party software**
* ✔ Use bundled OpenSSH
* ✔ Use HTTPS transport backend (default)

Finish installation.

---

## Step 3 — Verify Git

Open **Command Prompt**:

```bash
git --version
```

✅ If version appears → Git installed correctly
❌ If not recognized → proceed to Environment Variables section

---

# Creating a GitHub Account

1. Go to:
   👉 [https://github.com/](https://github.com/)

2. Click **Sign up**

3. Use:

* Username
* Strong password
* Verified email

4. After login, configure:

* Profile photo
* Bio
* Location

---

# Installing Python

## Step 1 — Download Python

1. Go to:
   👉 [https://www.python.org/downloads/](https://www.python.org/downloads/)

2. Download the **latest stable Python 3.x** (no need to stay on 3.9 anymore unless required).

![](https://github.com/kingd0mz/install-python-wiki/blob/main/Python%20Download%20Page.png)

---

## Step 2 — Install Python (CRITICAL SETTINGS)

Run the installer and check:

✅ ✔ Install launcher for all users
✅ ✔ **Add Python to PATH** (VERY IMPORTANT)

Then click **Install Now**.

![](https://github.com/kingd0mz/install-python-wiki/blob/main/python%20setup.png)
---

## Step 3 — Verify Python

Open Command Prompt:

```bash
python --version
pip --version
```

Expected:

* Python version shows
* Pip version shows

If not recognized → proceed to Environment Variables.

---

# Configuring Environment Variables (if needed)

⚠️ Only do this if Python or Git is not recognized.

---

## Step 1 — Locate Installation Paths

### For Python

Typical paths:

```
C:\Users\<your-user>\AppData\Local\Programs\Python\Python3x\
C:\Users\<your-user>\AppData\Local\Programs\Python\Python3x\Scripts\
```
![](https://github.com/kingd0mz/install-python-wiki/blob/main/search.png)

### For Git

Typical path:

```
C:\Program Files\Git\cmd
```

Copy these folder paths.

![](https://github.com/kingd0mz/install-python-wiki/blob/main/folder.png)

---

## Step 2 — Open Environment Variables

1. Press:

```
Win + R
```

2. Type:

```
sysdm.cpl
```
![](https://github.com/kingd0mz/install-python-wiki/blob/main/sysdmcpl.png)

3. Go to:

```
Advanced → Environment Variables
```

![](https://github.com/kingd0mz/install-python-wiki/blob/main/system-properties.png)

---

## Step 3 — Edit PATH

Under **User Variables**:

1. Select `Path`
2. Click **Edit**
3. Click **New**
4. Add the copied paths:

Add Python:

```
...Python3x\
...Python3x\Scripts\
```

Add Git (if needed):

```
C:\Program Files\Git\cmd
```

![](https://github.com/kingd0mz/install-python-wiki/blob/main/path.png)

5. Move them near the top (recommended)
6. Click **OK → OK → OK**

---

## Step 4 — Restart Terminals

IMPORTANT:

* Close VS Code
* Close Command Prompt
* Reopen them

---

## Step 5 — Final Verification

Run:

```bash
python --version
pip --version
git --version
```

✅ If all versions appear → environment is correctly configured.

---

# Recommended VS Code Extensions (2026 setup)

Inside VS Code Extensions tab, install:

* Python (Microsoft)
* Pylance
* GitLens
* Prettier
* ESLint (if doing JS/TS)
* Docker (optional but good for your stack)

---

# ✅ Quick Success Checklist

You should now have:

* [ ] VS Code opens
* [ ] Python runs
* [ ] pip runs
* [ ] Git runs
* [ ] GitHub account created
* [ ] PATH properly configured

# Configuring your environment variables

1. Go to search bar and type python. Click open file location.


2. Copy the address where Python.exe is located (the folder path)

3. Win + R --> sysdm.cpl


4. Advanced --> Environment Variables
5. User Variables --> PATH


6. Add New --> (Put the folder path here then move it to the top)
7. OK --> Save.
8. Restart VS Code to let it detect python.

