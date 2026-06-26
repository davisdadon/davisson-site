# DavisSon & Associates Inc. — Website

## Your complete step-by-step deployment guide

---

## STEP 1: Upload these files to GitHub

1. Go to **github.com** and log in as `davisdadon`
2. Click the **+** icon (top right) → **New repository**
3. Name it exactly: `davisson-site`
4. Set it to **Public**
5. Click **Create repository**
6. On the next screen, click **uploading an existing file**
7. Drag and drop ALL the files and folders from this package:
   - `index.html`
   - `blog.html`
   - `netlify.toml`
   - `admin/` (folder with index.html and config.yml inside)
   - `_posts/` (folder with the 3 blog post .md files inside)
8. Scroll down, click **Commit changes**

---

## STEP 2: Deploy to Netlify

1. Go to **netlify.com** and log in
2. Click **Add new site** → **Import an existing project**
3. Click **GitHub**
4. Authorise Netlify to access your GitHub (click the green button)
5. Find and click **davisson-site** in the list
6. Leave all settings as default — Netlify will detect them automatically
7. Click **Deploy site**
8. Wait about 60 seconds — Netlify will give you a temporary URL like `amazing-davisson-123.netlify.app`
9. Click the URL to confirm your site is live ✅

---

## STEP 3: Enable the Blog CMS (Decap CMS)

This gives you the admin panel to write and publish blog posts.

### 3a — Enable Netlify Identity
1. In Netlify, go to your site dashboard
2. Click **Site configuration** → **Identity**
3. Click **Enable Identity**
4. Under **Registration preferences**, select **Invite only**
5. Under **External providers**, click **Enable GitHub** (optional but convenient)
6. Scroll down to **Git Gateway** → click **Enable Git Gateway**

### 3b — Invite yourself as admin
1. Still in **Identity**, click **Invite users**
2. Enter `office@davissonassociates.com`
3. Check your email — click the invite link
4. Set your password

### 3c — Test the admin panel
1. Go to `yoursite.netlify.app/admin`
2. Log in with your email and password
3. You should see the **Blog Posts** section
4. Click **New Blog Post**, write something, hit **Publish**
5. Within 60 seconds, your new post appears on the live site ✅

---

## STEP 4: Connect your domain davissonassociates.com

This points your real domain to Netlify while keeping your Google email working.

### 4a — Add domain in Netlify
1. In Netlify, go to **Domain management** → **Add a domain**
2. Type `davissonassociates.com` and click **Verify**
3. Click **Add domain**
4. Netlify will show you DNS records to add — keep this page open

### 4b — Update DNS in Wix (website records only)
1. Log into Wix → **Dashboard → Domains → Manage DNS**
2. Find the **A record** that points to Wix's IP address
3. Change the **Value** to Netlify's IP: `75.2.60.5`
4. Find the **CNAME record** for `www`
5. Change the **Value** to: `davisdadon.netlify.app`
6. **DO NOT touch any MX records** — these control your Google email and must stay exactly as they are
7. Save changes

### 4c — Wait for DNS to update
DNS changes take between 1 hour and 24 hours to fully propagate.
Once done, `davissonassociates.com` will load your new Netlify site.

### 4d — Enable HTTPS in Netlify
1. In Netlify → **Domain management** → **HTTPS**
2. Click **Verify DNS configuration**
3. Click **Provision certificate**
4. Your site will now load securely with `https://` ✅

---

## STEP 5: Cancel your Wix premium subscription

Only do this AFTER confirming your new site loads correctly at `davissonassociates.com`.

1. Log into Wix → **Account Settings → Subscriptions**
2. Cancel the **Premium Website Plan**
3. Keep the **Domain** subscription if Wix holds your domain registration — you still need this to keep your domain active

---

## How to publish a new blog post (after setup)

1. Go to `davissonassociates.com/admin`
2. Log in with your email and password
3. Click **Blog Posts** → **New Blog Post**
4. Fill in: Title, Date, Author, Category, Excerpt, and Body
5. Click **Publish**
6. Your post is live on the website within 60 seconds

---

## Need help?

Contact the web developer or return to Claude (claude.ai) for any updates,
new sections, or changes to the website design.
