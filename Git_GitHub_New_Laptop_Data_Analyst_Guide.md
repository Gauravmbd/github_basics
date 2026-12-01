# Complete Git & GitHub Setup Guide for a New Laptop
## Windows + VS Code + Git + GitHub | Beginner to Data Analyst

This guide combines the steps covered in our session for setting up Git, GitHub, GitHub CLI, and VS Code on a new or second-hand Windows laptop, with a Data Analyst portfolio workflow in mind.

---

## 1. Git and GitHub: What are they?

- **Git:** A version control system that tracks changes in files and projects.
- **GitHub:** An online platform for hosting Git repositories, sharing projects, and collaborating.

| Git | GitHub |
|---|---|
| Works on your computer | Online platform |
| Tracks changes | Hosts repositories |
| Creates commits | Stores and shares commits |
| Can work offline | Accessed online |

---

## 2. Install the required software

- [Visual Studio Code](https://code.visualstudio.com/download) — editor for Python, SQL, notebooks, and projects.
- [Git for Windows](https://git-scm.com/downloads/win) — version control.
- [GitHub](https://github.com/) — create an account.
- [GitHub CLI](https://cli.github.com/) — manage GitHub authentication and workflows from the terminal.

Use default installation options unless you have a specific reason to change them. If the Git installer asks for a default editor, select VS Code if available.

---

## 3. Verify Git installation

1. Search for **Git Bash** in Windows and open it.
2. Run:

```bash
git --version
```

3. Verify GitHub CLI:

```bash
gh --version
```

If either command is not recognized, install the corresponding software and reopen the terminal.

---

## 4. Remove a previous developer's account (second-hand computer)

### 4.1 Check existing global Git settings

```bash
git config --global --list
```

Check the name and email:

```bash
git config --global user.name
git config --global user.email
```

If a previous developer's email is listed, you can remove the global email:

```bash
git config --global --unset user.email
```

If a previous name is set and you want to remove it:

```bash
git config --global --unset user.name
```

These commands remove global Git identity settings; they do not delete projects or repositories.

### 4.2 Remove GitHub credentials from Windows Credential Manager

1. Search for **Credential Manager** in Windows.
2. Open it.
3. Select **Windows Credentials**.
4. Find GitHub-related entries, such as `git:https://github.com`.
5. Expand the relevant entry and choose **Remove**.

Remove only GitHub-related credentials, not unrelated Windows, Microsoft, Wi-Fi, or other credentials.

### 4.3 Sign out of the old GitHub CLI account

Check:

```bash
gh auth status
```

If the old account is shown, log it out. Replace the username with the old account's actual username:

```bash
gh auth logout -h github.com -u OLD_USERNAME
```

---

## 5. Configure your own Git identity

Set your preferred commit name:

```bash
git config --global user.name "Gaurav Kumar"
```

Set your GitHub-associated email (or GitHub noreply email):

```bash
git config --global user.email "YOUR_GITHUB_EMAIL"
```

Example:

```bash
git config --global user.email "your-email@gmail.com"
```

Verify:

```bash
git config --global --list
```

Expected settings should include your name and email:

```text
user.name=Gaurav Kumar
user.email=your-email@gmail.com
```

---

## 6. Log in to GitHub using GitHub CLI

Run:

```bash
gh auth login -h github.com
```

Choose the following when prompted:

| Prompt | Recommended selection |
|---|---|
| Host | GitHub.com |
| Protocol | HTTPS |
| Authenticate Git with your GitHub credentials? | Yes |
| Authentication method | Login with a web browser |

Follow the browser/device-code flow:

1. A code will appear in the terminal.
2. Open the device activation page shown by the CLI.
3. Enter the code.
4. Sign in to your GitHub account.
5. Approve **Authorize GitHub CLI** if prompted.

Verify the login:

```bash
gh auth status
```

Look for your account and `Active account: true`.

---

## 7. Sign in to GitHub in VS Code

1. Open VS Code.
2. Click the Accounts/profile icon.
3. Choose sign in to GitHub.
4. Follow the browser sign-in and authorization steps.

VS Code's sign-in and Git CLI authentication can be separate, so verify both.

### Check Git integration in VS Code

- Press `Ctrl + Shift + P`.
- Search for `Git: Show Git Output`.

### Open the terminal

- Shortcut: `Ctrl + ~`
- Or select **Terminal > New Terminal**.

### Optional: Set Git Bash as VS Code's default terminal

1. Open the terminal.
2. Select the terminal profile dropdown.
3. Choose **Select Default Profile**.
4. Select **Git Bash**.
5. Open a new terminal.

PowerShell also supports Git commands.

---

## 8. Test Git and GitHub with a sample project

### 8.1 Create a project folder

In Git Bash or the VS Code terminal:

```bash
mkdir github-test
cd github-test
git init
```

### 8.2 Create `index.html`

Create a new file named `index.html` in VS Code and paste:

```html
<!DOCTYPE html>
<html>
<head>
    <title>GitHub Test</title>
</head>
<body>
    <h1>Hello Gaurav!</h1>
    <p>My Git and GitHub setup is working.</p>
</body>
</html>
```

Save the file.

### 8.3 Stage and commit

```bash
git add .
git commit -m "First test commit"
```

If the commit succeeds, your local Git setup is working.

### 8.4 Create a repository on GitHub

1. Open [github.com/new](https://github.com/new).
2. Repository name: `github-test`.
3. Choose Public or Private.
4. Create the repository.

For this existing local project, create an empty remote repository (do not initialize it with README, license, or `.gitignore` for the simplest first push).

### 8.5 Push the project to GitHub

Replace the username and repository name with your actual values:

```bash
git branch -M main
git remote add origin https://github.com/GITHUB_USERNAME/github-test.git
git push -u origin main
```

If the push succeeds, your project is online.

---

## 9. Everyday Git workflow

Use these commands when working on a project:

### Check changes

```bash
git status
```

### Stage changes

```bash
git add .
```

Review staged files with `git status` before committing. Do not stage secrets or confidential files.

### Commit

```bash
git commit -m "Describe your changes"
```

Examples:

```bash
git commit -m "Add sales data cleaning"
git commit -m "Create monthly sales charts"
git commit -m "Add SQL analysis queries"
```

### Push to GitHub

```bash
git push
```

---

## 10. Git command cheat sheet

| Command | Purpose |
|---|---|
| `git --version` | Check Git version |
| `git init` | Initialize a repository |
| `git status` | Check working-tree changes |
| `git add .` | Stage changes |
| `git add filename` | Stage a specific file |
| `git commit -m "message"` | Create a commit |
| `git push` | Upload commits |
| `git pull` | Fetch and integrate remote changes |
| `git clone URL` | Clone a repository |
| `git log --oneline` | View commit history |
| `git branch` | List branches |
| `git branch -M main` | Rename branch |
| `git remote -v` | Show remote URLs |
| `git remote add origin URL` | Add a remote |
| `git remote remove origin` | Remove a remote |
| `git config --global --list` | View global Git settings |
| `gh auth status` | Check GitHub CLI login |

---

## 11. Clone an existing GitHub project

1. Open the repository on GitHub.
2. Click the green **Code** button.
3. Copy the HTTPS URL.
4. In the terminal, run:

```bash
git clone https://github.com/GITHUB_USERNAME/REPOSITORY.git
cd REPOSITORY
code .
```

The last command opens the folder in VS Code if the `code` command is available.

---

## 12. GitHub portfolio ideas for a Data Analyst

Use GitHub to document and showcase projects, scripts, SQL queries, notebooks, and analysis findings.

| Repository name | Suggested project |
|---|---|
| `excel-sales-dashboard` | Excel sales dashboard |
| `sql-business-analysis` | SQL business analysis |
| `python-eda` | Exploratory Data Analysis |
| `customer-analysis` | Customer analysis or segmentation |
| `powerbi-sales-dashboard` | Power BI dashboard documentation |
| `data-analyst-portfolio` | Portfolio overview |

Aim for several well-documented projects that demonstrate analytical thinking, methodology, and business insights.

---

## 13. Suggested Data Analyst project structure

```text
sales-analysis/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── sales_analysis.ipynb
│
├── sql/
│   └── analysis_queries.sql
│
├── reports/
│   └── insights.md
│
├── visuals/
│   └── sales_chart.png
│
├── README.md
├── .gitignore
└── requirements.txt
```

| Folder/file | Purpose |
|---|---|
| `data/raw` | Original datasets |
| `data/processed` | Cleaned datasets |
| `notebooks` | Python analysis notebooks |
| `sql` | SQL queries |
| `reports` | Findings and insights |
| `visuals` | Charts and images |
| `README.md` | Project explanation |
| `.gitignore` | Exclude unwanted files |
| `requirements.txt` | Python package list |

Adapt the structure to the size and requirements of the project.

---

## 14. Example `.gitignore` for Data Analyst projects

Create a `.gitignore` file in your project's root directory:

```gitignore
# Python cache
__pycache__/
*.pyc

# Virtual environment
venv/
.env/

# Jupyter
.ipynb_checkpoints/

# Credentials
.env
*.pem
*.key

# Logs
*.log

# Sensitive datasets
data/private/
data/confidential/
```

### Data safety rules

- Use public datasets where possible.
- Check dataset licenses and terms.
- Anonymize personal/customer data.
- Never upload confidential company files.
- Never commit passwords, API keys, or credentials.

`.gitignore` does not remove files that have already been committed.

---

## 15. Common errors and solutions

### Error: `Author identity unknown`

Configure your identity:

```bash
git config --global user.name "Gaurav Kumar"
git config --global user.email "YOUR_GITHUB_EMAIL"
```

### Error: `Repository not found`

Check:

```bash
git remote -v
```

Possible causes: incorrect URL, private repository, insufficient permissions, or deleted repository.

### Error: `remote origin already exists`

Check:

```bash
git remote -v
```

Update the remote if needed:

```bash
git remote set-url origin https://github.com/GITHUB_USERNAME/REPOSITORY.git
```

### Error: `Authentication failed`

Check:

```bash
gh auth status
```

If necessary:

```bash
gh auth logout
gh auth login
```

### Message: `nothing to commit, working tree clean`

Git sees no uncommitted changes.

### Push rejected because remote has changes

If the remote has changes that your local branch does not have, and you know you want to integrate them:

```bash
git pull --rebase origin main
git push
```

Resolve any conflicts before pushing. Avoid `git push --force` unless you understand its consequences.

---

## 16. New laptop setup checklist

### Installation
- [ ] Install Git.
- [ ] Install VS Code.
- [ ] Install GitHub CLI.

### Git configuration
- [ ] Check Git version.
- [ ] Configure Git name.
- [ ] Configure Git email.
- [ ] Verify global Git settings.

### GitHub authentication
- [ ] Check Windows Credential Manager (if applicable).
- [ ] Remove old GitHub credentials (if applicable).
- [ ] Log in using GitHub CLI.
- [ ] Verify CLI authentication.
- [ ] Sign in to GitHub in VS Code.

### Test
- [ ] Create a test project.
- [ ] Run `git init`.
- [ ] Make a commit.
- [ ] Create a GitHub repository.
- [ ] Push the project.

### Data Analyst projects
- [ ] Create an appropriate project folder structure.
- [ ] Add `.gitignore`.
- [ ] Write a `README.md`.
- [ ] Upload the project.

---

## 17. Suggested Data Analyst learning roadmap

| Stage | Focus | Suggested topics |
|---|---|---|
| Month 1 | Excel | Formulas, Pivot Tables, charts, cleaning |
| Month 2 | SQL | SELECT, WHERE, JOIN, GROUP BY, window functions |
| Month 3 | Python | Pandas, NumPy, Matplotlib, EDA |
| Month 4 | Power BI | Data modeling, DAX, Power Query, dashboards |
| Months 5–6 | Portfolio | 5–8 projects, GitHub portfolio, resume, interview prep |

This is a suggested sequence, not a guaranteed job timeline. Progress depends on practice, project quality, and interview preparation.

---

## 18. Official resources

- [Git for Windows](https://git-scm.com/downloads/win)
- [GitHub](https://github.com/)
- [GitHub CLI](https://cli.github.com/)
- [VS Code](https://code.visualstudio.com/download)
- [GitHub CLI Quickstart](https://docs.github.com/en/github-cli/github-cli/quickstart)
- [Getting Started with Git](https://docs.github.com/en/get-started/learning-to-code/getting-started-with-git)
- [GitHub in VS Code](https://code.visualstudio.com/docs/sourcecontrol/github)

---

## 19. Long-term goal

**Excel + SQL + Python + Power BI + GitHub Portfolio**

Practice these skills using real datasets and build a portfolio of well-documented projects to demonstrate your Data Analyst capabilities.

**Next suggested step:** Set up Python, Jupyter Notebook, and Pandas in VS Code, then start your first real data analysis project.
