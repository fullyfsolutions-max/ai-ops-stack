# 🎯 Simple Setup Guide (For Non-Technical People)

## BEFORE YOU START

Do you have:
- ✅ A computer or Mac (not just Chromebook)
- ✅ At least 20GB free storage
- ✅ Internet connection
- ✅ 30 minutes of free time

If YES → Continue below
If NO → See "Alternative Options" section at end

---

## **What You're Installing**

Think of it like building a restaurant:
- **Docker** = The building
- **Docker Compose** = The blueprint
- **n8n** = The kitchen (makes things happen)
- **EspoCRM** = The customer notebook (remembers everyone)
- **ERPNext** = The cash register + office desk
- **MySQL** = The file cabinet (stores everything)

---

## **STEP 1: Install Docker (10 minutes)**

Docker is a **container** - it's like a box that holds everything your business system needs.

### On Mac:
1. Go to: `https://www.docker.com/products/docker-desktop`
2. Click **Download for Mac**
3. Wait for download (it's big - about 500MB)
4. Double-click the file `Docker.dmg`
5. Drag the **Docker icon** to **Applications**
6. Wait for installation
7. Open **Applications** → Double-click **Docker**
8. Enter your password if asked
9. Wait for Docker to start (you'll see an icon in top menu bar)

### On Windows:
1. Go to: `https://www.docker.com/products/docker-desktop`
2. Click **Download for Windows**
3. Wait for download
4. Double-click the downloaded file
5. Follow installation wizard
6. Restart your computer when asked
7. Docker will start automatically

### On Linux:
1. Open Terminal
2. Copy-paste:
```bash
sudo apt-get update
sudo apt-get install docker.io docker-compose
```
3. Wait for installation

---

## **STEP 2: Download Your Project (5 minutes)**

### On Mac or Windows (Easiest):

1. Go to: `https://github.com/fullyfsolutions-max/ai-ops-stack`
2. Click **Code** (green button, top right)
3. Click **Download ZIP**
4. Wait for download
5. Double-click the ZIP file to unzip it
6. You now have a folder called `ai-ops-stack`

### On Linux:
1. Open Terminal
2. Copy-paste:
```bash
git clone https://github.com/fullyfsolutions-max/ai-ops-stack.git
cd ai-ops-stack
```

---

## **STEP 3: Start Everything (5 minutes)**

### On Mac or Windows:

1. **Open Terminal** (or Command Prompt on Windows)
2. Navigate to your folder:
   ```
   On Mac: open Finder → drag ai-ops-stack folder to Terminal
   On Windows: right-click ai-ops-stack folder → "Open in Terminal"
   ```

3. **Type this command:**
   ```bash
   docker-compose up -d
   ```

4. **Press Enter**

5. **Wait 2-3 minutes** while everything downloads and starts

6. **When it stops printing text**, type:
   ```bash
   docker-compose logs
   ```

7. **If you see green checkmarks ✅**, everything is working!

---

## **STEP 4: Open Your Systems**

Now you can access everything! Open your web browser and visit:

### 🔧 n8n (Workflow Automation)
- **Go to:** `http://localhost:5678`
- **Username:** `admin`
- **Password:** `change-me-secure-password`
- **What is it?** This is where workflows (automated tasks) are created

### 👥 EspoCRM (Customer Data)
- **Go to:** `http://localhost:8080`
- **What is it?** This is your customer database - remembers who your customers are
- **First time?** It will ask you to set up. Click "Install"

### 💼 ERPNext (Business Platform)
- **Go to:** `http://localhost:8000`
- **What is it?** Your office desk - invoices, accounting, projects, etc.
- **First time?** It will ask for setup

### 📊 Database Manager (Optional)
- **Go to:** `http://localhost:8888`
- **What is it?** Advanced - where all the data is stored
- **For experts only**

---

## **STEP 5: Create Your First Workflow (15 minutes)**

### Simple Example: "Send me a daily sales report"

1. **Open n8n:** `http://localhost:5678`

2. **Click "+ New"**

3. **Name it:** "Daily Sales Report"

4. **Click "+ Add node"** (starts workflow)

5. **Search and add:** "Schedule"
   - Set to: Daily at 9 AM

6. **Click "+ Add node"** (next step)

7. **Search and add:** "Email Send"
   - To: your@email.com
   - Subject: "Daily Sales Report"
   - Body: "Your sales report for today"

8. **Click "Save"**

9. **Click "Active"** to turn it on

10. **Done!** ✅ You'll get an email every day at 9 AM

---

## **STEP 6: Connect to ChatGPT (15 minutes)**

### Get ChatGPT to Control Everything

1. **Go to:** `https://platform.openai.com/api-keys`
2. **Sign in** with your ChatGPT account
3. **Click "Create new secret key"**
4. **Copy the key** (save it somewhere safe!)
5. **In n8n:** Add an OpenAI node
6. **Paste the key**
7. **Now you can talk to ChatGPT** and it will run your workflows!

See: `/docs/CHATGPT-INTEGRATION-COMMANDER.md` for full guide

---

## **Common Problems & Solutions**

### Problem: "Docker not found"
**Solution:**
- Make sure Docker is running (check top menu bar on Mac)
- Restart Docker if not running
- Close and reopen Terminal

### Problem: "Port 5678 already in use"
**Solution:**
- Another app is using that port
- Type: `lsof -i :5678` (on Mac/Linux)
- Close the other app
- Try again

### Problem: "Can't access http://localhost:5678"
**Solution:**
- Wait 2-3 more minutes (apps are still starting)
- Refresh the page (Cmd+R or Ctrl+R)
- Check that Docker is running

### Problem: "Needs a lot of space/memory"
**Solution:**
- This system uses ~2GB of RAM and 10GB storage
- If you don't have it, use "Cloud Option" (below)

---

## **CLOUD OPTION (If You Don't Have a Powerful Computer)**

Don't have space/power to run everything locally? No problem!

### Option 1: Use Free Tier Cloud
- **Heroku** (free tier) - `heroku.com`
- **Railway** (free tier) - `railway.app`
- **Render** (free tier) - `render.com`

### Option 2: Rent a Server
- **DigitalOcean Droplet** - $5/month for basic
- **Linode** - $5/month
- **AWS Free Tier** - Free for 1 year

**Need help?** See `/docs/CLOUD-DEPLOYMENT.md`

---

## **Basic Commands (Copy-Paste)**

```bash
# Start everything
docker-compose up -d

# See status
docker-compose ps

# See logs (for troubleshooting)
docker-compose logs -f

# Stop everything
docker-compose stop

# Start again
docker-compose start

# Remove everything (careful!)
docker-compose down

# Update to latest versions
docker-compose pull
docker-compose up -d
```

---

## **What to Do Next**

1. ✅ Everything is running
2. ✅ Read: `/docs/00-SIMPLE-ARCHITECTURE.md`
3. ✅ Try: Create your first workflow in n8n
4. ✅ Learn: How to integrate ChatGPT
5. ✅ Explore: Each system's features
6. ✅ Automate: Your first business process

---

## **Need Help?**

- **n8n Help:** `https://docs.n8n.io`
- **EspoCRM Help:** `https://docs.espocrm.com`
- **ERPNext Help:** `https://docs.erpnext.com`
- **Docker Help:** `https://docs.docker.com`

---

**Congratulations! You're now running an enterprise AI system! 🎉**