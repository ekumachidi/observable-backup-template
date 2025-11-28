# Nightly Observable Backup

**Welcome to your automated safety net.**

This repository is a template designed to automatically back up your work from **Observable** to **GitHub** every night.

### What does this do?

Once you set this up, a "robot" (GitHub Action) will run every night at **2:00 AM**. It will:

1.  Connect to your private Observable notebook.
2.  Download the latest version of your code.
3.  Save it securely in this repository.

This ensures you always have a version-controlled history of your research, even if you accidentally delete cells or lose access to your notebook.

---

### Setup Guide 🧑‍🦯‍➡️

#### 1. Create your Repo

Click the green **[ Use this template ]** button at the top right of this page to create your own copy of this repository. Name it something clear (e.g., `backup-my-project`).

#### 2. Get your Observable API Key

- Log in to Observable.
- Go to **Settings > API Keys**.
- Click **Create new key**.
- **Copy it immediately!** (You won't be able to see it again).

#### 3. Add the Secret to GitHub

- In your new GitHub repository, go to **Settings > Secrets and variables > Actions**.
- Under "Repository secrets", click **New repository secret**.
- **Name:** `OBSERVABLE_API_KEY` (Must be exactly this).
- **Value:** Paste the API key you copied in Step 2.
- Click **Add secret**.

#### 4. Tell GitHub which Notebook to save

- On the same page, click the **Variables** tab (next to the Secrets tab).
- Click **New repository variable**.
- **Name:** `OBSERVABLE_NOTEBOOK_ID`
- **Value:** Enter the path to your notebook.
  - _Example:_ If your notebook URL is `https://observablehq.com/d/@my-name/my-project`, the ID is `@my-name/my-project`.

#### 5. Test it!

- Go to the **Actions** tab at the top of your repository.
- Click **Nightly Observable Backup** in the left sidebar.
- Click the **Run workflow** button (on the right).
- Wait about 30 seconds. If you see a green checkmark ✅, your backup is active!

---

### Troubleshooting

- **Red ❌ (Error):** Check the "Run workflow" logs.
  - If it says "403 Forbidden" or "Empty File", check your **API Key**.
  - If it says "404 Not Found", check your **Notebook ID** (it should include the `@` symbol).
- **Need Help?** Contact me for support.
