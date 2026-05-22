# How to Use GitHub on Chromebook (Simple Guide)

## What is GitHub?
Think of GitHub like **Google Drive for code/documents**. You upload files, make changes, and everything is backed up online. Multiple people can work on the same project together.

---

## **Option 1: GitHub Web (EASIEST - No Downloads Needed)**

### Step 1: Go to GitHub.com
1. Open your Chromebook browser (Chrome)
2. Type: `github.com` in the address bar
3. Click **Sign In** (top right)
4. Enter your username and password

### Step 2: Find Your Project
1. Click your **profile icon** (top right)
2. Click **"Your repositories"**
3. Click **"ai-ops-stack"**

### Step 3: View Files
- You'll see all the files in folders
- Click any file to read it
- Click the **pencil icon** ✏️ to edit

### Step 4: Make Changes
1. Click the **pencil icon** ✏️ on any file
2. Make your changes in the text box
3. Scroll down to **"Commit changes"**
4. Add a message like: *"Updated setup instructions"*
5. Click **"Commit changes"** button
6. Done! ✅

### Step 5: Upload New Files
1. Click **"Add file"** → **"Create new file"**
2. Name your file (example: `my-notes.txt`)
3. Write content
4. Click **"Commit new file"**

---

## **Option 2: GitHub Desktop App (More Powerful)**

### Step 1: Install GitHub Desktop
1. Go to: `https://desktop.github.com/`
2. Click **Download** (it will download for Mac/Windows)
   - **On Chromebook:** You'll need to enable Linux first (see Step 2)

### Step 2: Enable Linux on Chromebook (If Not Already Done)
1. Click **Settings** (gear icon)
2. Search for **"Linux"**
3. Click **"Linux development environment"**
4. Click **"Turn on"**
5. Wait 5-10 minutes for Linux to install

### Step 3: Install GitHub Desktop on Linux
1. Open **Terminal** (search for it in apps)
2. Copy-paste this command:
```bash
wget -q https://github.com/sharkdp/bat/releases/download/v0.23.0/bat_0.23.0_amd64.deb
sudo dpkg -i bat_0.23.0_amd64.deb
```
3. Wait for it to finish
4. Now type:
```bash
git --version
```
   - If it shows a version number, Git is installed! ✅

### Step 4: Use Git in Terminal (Simple Commands)

**Download the project:**
```bash
git clone https://github.com/fullyfsolutions-max/ai-ops-stack.git
cd ai-ops-stack
```

**See what files changed:**
```bash
git status
```

**Save your changes:**
```bash
git add .
git commit -m "My changes here"
git push
```

---

## **Option 3: VS Code on Chromebook (BEST for Editing)**

### Step 1: Install VS Code on Linux
1. Open **Terminal**
2. Copy-paste:
```bash
sudo apt update
sudo apt install code
```
3. Wait for installation

### Step 2: Open Your Project
1. Open **VS Code** (search in apps)
2. Click **File** → **Open Folder**
3. Navigate to your `ai-ops-stack` folder
4. Click **Open**

### Step 3: Edit Files Easily
- Click any file on the left
- Edit in the middle
- Changes are auto-saved

### Step 4: Upload Changes to GitHub
1. Click the **Source Control icon** (left sidebar, looks like branching lines)
2. You'll see all changed files
3. Type a message: *"Updated documentation"*
4. Click **Commit**
5. Click **Push** (upload to GitHub)

---

## **Simple Command Guide (Copy-Paste)**

### First Time Setup
```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@gmail.com"
```

### Download Project
```bash
git clone https://github.com/fullyfsolutions-max/ai-ops-stack.git
cd ai-ops-stack
```

### Make Changes & Upload
```bash
# See what you changed
git status

# Add all changes
git add .

# Save with a note
git commit -m "What you changed"

# Upload to GitHub
git push
```

### Download Latest Changes (Someone Else Edited)
```bash
git pull
```

---

## **Recommended for You: Use Web Version**

Since you're on a Chromebook and not a developer, **I recommend using GitHub Web**:

✅ **Pros:**
- No installation needed
- Works in browser
- Simple point-and-click editing
- Can see changes immediately

❌ **Cons:**
- Can only edit one file at a time
- Slower for big changes

### **Steps to Use Web Version:**

1. **Go to:** `github.com/fullyfsolutions-max/ai-ops-stack`
2. **Find the file** you want to edit (scroll through folders)
3. **Click the pencil** ✏️ icon
4. **Type your changes**
5. **Scroll down** → Click **"Commit changes"**
6. **Add a message** describing what you changed
7. **Click "Commit changes"** → Done! ✅

---

## **Getting Help**

**If you get an error:**
1. Copy the error message
2. Go to `github.com/fullyfsolutions-max/ai-ops-stack`
3. Click **Issues** (top menu)
4. Click **"New issue"**
5. Paste the error and describe what you were doing
6. Click **"Submit new issue"**

We'll help you! 🤝

---

## **Video Tutorials (Watch These)**

- **GitHub Basics:** Search YouTube for "GitHub tutorial for beginners"
- **Git Commands:** Search YouTube for "git commands explained"
- **Chromebook Linux:** Search YouTube for "enable Linux on Chromebook"

---

## **Next Steps**

1. ✅ Go to `github.com/fullyfsolutions-max/ai-ops-stack`
2. ✅ Click **Star** (top right) to bookmark the project
3. ✅ Read the `README.md` file
4. ✅ Follow the setup instructions in `/docs/`
5. ✅ Come back here when you need help!

**You've got this! 🚀**
