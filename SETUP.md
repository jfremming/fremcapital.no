# Frem Capital Website — Setup Guide

## Part 1: Landing page on GitHub Pages (fremcapital.no)

### Step 1: Create the repo on GitHub
1. Go to https://github.com/new
2. Repository name: `fremcapital.no`
3. Set to **Public**
4. Click **Create repository**

### Step 2: Push the website files
Open a terminal/command prompt on your computer and run these commands:

```
cd "C:\Users\jonas\OneDrive\1 Frem Capital\Dashboard\website"
git init
git add .
git commit -m "Initial landing page"
git branch -M main
git remote add origin https://github.com/jfremming/fremcapital.no.git
git push -u origin main
```

### Step 3: Enable GitHub Pages
1. Go to https://github.com/jfremming/fremcapital.no/settings/pages
2. Under **Source**, select **Deploy from a branch**
3. Branch: **main**, folder: **/ (root)**
4. Click **Save**

### Step 4: Set up DNS at Domeneshop
1. Log in at https://www.domeneshop.no
2. Click on **fremcapital.no** → **DNS**
3. **Delete** any existing A records for `@` (the root domain)
4. Add these 4 A records (Host: `@`, Type: A):
   - 185.199.108.153
   - 185.199.109.153
   - 185.199.110.153
   - 185.199.111.153
5. Add a CNAME record:
   - Host: `www`
   - Type: CNAME
   - Value: `jfremming.github.io`

### Step 5: Enable HTTPS
1. Wait 10-30 minutes for DNS to propagate
2. Go to https://github.com/jfremming/fremcapital.no/settings/pages
3. Check **Enforce HTTPS**

Your landing page should now be live at https://fremcapital.no


---

## Part 2: Streamlit dashboard via Cloudflare Tunnel (your second computer)

### Step 1: Install cloudflared on the second computer
Download from: https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/

For Windows, download the .msi installer and run it.

### Step 2: Add your domain to Cloudflare
1. Log in at https://dash.cloudflare.com
2. Click **Add a site** → enter `fremcapital.no` → select **Free** plan
3. Cloudflare will show you two nameservers (e.g. `anna.ns.cloudflare.com`)
4. Go to Domeneshop → fremcapital.no → **Nameservers**
5. Change nameservers to the two Cloudflare gave you
6. Wait for Cloudflare to confirm (usually 5-30 min)

**IMPORTANT:** After switching to Cloudflare nameservers, re-add the GitHub Pages DNS records in Cloudflare's DNS dashboard (same 4 A records + www CNAME from Part 1 Step 4).

### Step 3: Authenticate cloudflared
Open a terminal on your second computer and run:
```
cloudflared login
```
This opens a browser — select fremcapital.no.

### Step 4: Create the tunnel
```
cloudflared tunnel create frem-dashboard
```
Note the tunnel ID it gives you.

### Step 5: Configure the tunnel
Create a file at `C:\Users\jonas\.cloudflared\config.yml` with:

```yaml
tunnel: <YOUR-TUNNEL-ID>
credentials-file: C:\Users\jonas\.cloudflared\<YOUR-TUNNEL-ID>.json

ingress:
  - hostname: dashboard.fremcapital.no
    service: http://localhost:8501
  - service: http_status:404
```

### Step 6: Add DNS route
```
cloudflared tunnel route dns frem-dashboard dashboard.fremcapital.no
```

### Step 7: Start Streamlit + tunnel on the second computer
Terminal 1 — start Streamlit:
```
cd "C:\Users\jonas\OneDrive\1 Frem Capital\Dashboard"
streamlit run Portfolio.py --server.port 8501
```

Terminal 2 — start the tunnel:
```
cloudflared tunnel run frem-dashboard
```

Your dashboard is now live at https://dashboard.fremcapital.no

### Step 8: Update the landing page login link
Change the Investor Login link in index.html from `/dashboard` to `https://dashboard.fremcapital.no` and push to GitHub.

### Step 9 (optional): Run tunnel as Windows service
To keep the tunnel running even when you're not logged in:
```
cloudflared service install
```

---

## Summary

| URL | What | Hosted on |
|-----|------|-----------|
| https://fremcapital.no | Landing page | GitHub Pages (free, always on) |
| https://dashboard.fremcapital.no | Streamlit dashboard | Your second computer via Cloudflare Tunnel |
