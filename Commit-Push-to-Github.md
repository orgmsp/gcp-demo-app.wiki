Here are the exact commands to **commit and push your Terraform + Cloud Build demo code to GitHub**, assuming you’ve already created a new empty repository on GitHub (e.g., `https://github.com/your-username/gcp-demo-app`).

---

### ✅ Step-by-Step: Commit & Push to GitHub

#### 1. **Initialize Git (if not already done)**
```bash
# Navigate to your project folder
cd gcp-demo-app

# Initialize Git repo
git init
```

#### 2. **Add your files**
Make sure these files exist in your directory:
- `main.tf`
- `variables.tf`
- `outputs.tf`
- `startup.sh`
- `cloudbuild.yaml`

> 💡 If you haven’t created them yet, create them first using the content from previous answers.

#### 3. **Stage all files**
```bash
git add main.tf variables.tf outputs.tf startup.sh cloudbuild.yaml
```

> 🚫 **Do NOT commit secrets!**  
> Since we’re using **keyless auth (Workload Identity)**, there are **no keys or secrets** to leak — safe to commit!

#### 4. **Commit with a meaningful message**
```bash
git commit -m "feat: add GCP demo app with Terraform + Cloud Build CI/CD"
```

#### 5. **Link to your GitHub repository**
Replace `your-username` and `repo-name` with your actual GitHub info:
```bash
git remote add origin https://github.com/your-username/gcp-demo-app.git
```

> 🔐 **Prefer SSH?** Use:  
> `git remote add origin git@github.com:your-username/gcp-demo-app.git`

#### 6. **Push to GitHub (main branch)**
```bash
git branch -M main
git push -u origin main
```

---

### ✅ Verify Success
- Go to your GitHub repo in the browser.
- You should see all 5 files.
- **Cloud Build will auto-trigger** (if you already set up the trigger in GCP).

> ⚠️ **First push tip**: If this is the first time, Cloud Build may take 1–2 minutes to start after the push.

---

### 🔄 Future Updates
After making changes (e.g., updating `startup.sh`):
```bash
git add .
git commit -m "chore: update demo page content"
git push
```
→ Cloud Build will **automatically redeploy** your VM!

---

### 🧼 Optional: Add `.gitignore`
To keep your repo clean, create a `.gitignore`:
```bash
echo ".terraform/
*.tfstate
*.tfstate.backup
terraform.tfvars
" > .gitignore

git add .gitignore
git commit -m "chore: add .gitignore"
git push
```

---

