Windows users aur absolute beginners ke liye ek step-by-step, easy-to-follow Git aur GitHub learning roadmap niche diya gaya hai:

### Chapter 1: Git aur GitHub Kya Hai? (Basic Concept)

- **Version Control samjhein:** Ise kisi video game ke **Save Points** ki tarah dekhein. Jab aap koi SQL query ya Python script likhte hain, toh har step ka ek snapshot save hota rehta hai taaki galti hone par aap purane version par wapas ja sakein.
- **Git vs GitHub:**
- **Git** ek software hai jo aapke Windows laptop par locally install hota hai aur files ke changes track karta hai.
- **GitHub** ek website (cloud platform) hai jahan aap apna code online upload karte hain, safe rakhte hain, aur recruiters ya team ke saath share karte hain.

### Chapter 2: Windows par Tools Install Karna

- **VS Code Install Karein:** Sabse pehle Windows ke liye **Visual Studio Code (VS Code)** download karke install karein. Yeh aapka main code editor hoga.
- **Git for Windows Install Karein:** `git-scm.com` se Windows installer (`.exe`) download karein. Installation ke waqt bas 2 settings par dhyan dein (baaki sab _Next_ rehne dein):

1. **Default Editor:** Vim ki jagah **Visual Studio Code** select karein.
2. **Initial Branch Name:** Override karke **`main`** likhein (kyunki GitHub bhi `main` use karta hai).

- **Git Bash Check Karein:** Start menu mein **Git Bash** search karke open karein. Yahi aapka command terminal hoga.

### Chapter 3: GitHub Account aur First-Time Setup

- **Free Account Banayein:** `github.com` par apna account banayein. Apna username professional rakhein (jaise `rahul-data-analyst`), kyunki yeh aapke resume par jayega.
- **Git ko Apna Naam Batayein:** Git Bash kholkar yeh 2 commands chalayein taaki Git ko pata rahe ki changes kaun save kar raha hai:
- `git config --global user.name "Aapka Naam"`
- `git config --global user.email "aapki-github-email@gmail.com"`

### Chapter 4: Windows Folders aur Terminal Basics

- **Terminal se Dar Khatam Karein:** Windows File Explorer mein click karne ke bajay Git Bash se folders mein jana seekhein:
- `pwd` — Check karne ke liye ki aap abhi kis folder mein hain.
- `ls` — Us folder ke andar ki files dekhne ke liye.
- `cd Desktop` — Kisi folder ke andar jane ke liye (jaise Desktop par ek `Data_Projects` folder banayein aur usmein jayein).

### Chapter 5: Local Project Setup aur Pehla Save (Commit)

- **Folder ko Track Karna (`git init`):** Apne project folder mein jakar `git init` likhein. Isse us folder mein Git activate ho jayega.
- **3-Step Save Formula:**

1. **Edit:** Apni `.py` ya `.sql` file banayein aur save (`Ctrl + S`) karein.
2. **Stage (`git add .`):** Git ko batayein ki kaun-si files save karni hain.
3. **Commit (`git commit -m "message"`):** Ek chhote note ke saath permanent snapshot save karein (jaise `"Added sales cleaning script"`).

- **Status Check:** Kisi bhi waqt `git status` likhkar dekhein ki kaun-si file save hui hai aur kaun-si baaki hai.

### Chapter 6: VS Code ke Saath Fast Workflow

- **Commands ki Jagah Buttons:** Jab aap apna folder VS Code mein kholte hain, toh left side mein **Source Control** (branch jaisa icon) dikhta hai.
- **One-Click Save:** Aap bina command likhe yahin se files ke changes dekh sakte hain, `+` button dabakar stage kar sakte hain, aur upar message likhkar direct **Commit** kar sakte hain.

### Chapter 7: Galti Sudharna (Time Travel)

- **History Dekhna (`git log`):** Ab tak ke saare saves aur unke unique ID (hash code) dekhne ke liye `git log` chalayein.
- **Purane Code par Jana:** Agar naya code likhne se script kharab ho gayi hai, toh purane commit ka ID copy karke `git checkout <commit-id>` chalayein. Aap purane code ko dekh aur copy kar payenge. Wapas aane ke liye `git checkout main` likhein.

### Chapter 8: Branching aur Merging (Safe Experimenting)

- **Alag Copy Banana:** Main project ko kharab kiye bina koi naya chart ya analysis try karne ke liye `git checkout -b test-analysis` likhein. Isse ek alag **Branch** ban jayegi.
- **Kaam Wapas Jodna:** Jab naya analysis sahi kaam karne lage, toh `git checkout main` se main branch par aayein aur `git merge test-analysis` chalakar naya kaam main project mein jod dein.

### Chapter 9: Local Project ko GitHub par Upload (Push) Karna

- **Online Repo Banayein:** GitHub website par jakar **New Repository** banayein (ise _Public_ rakhein).
- **Laptop aur GitHub ko Jodein:** GitHub par dikh rahe commands copy karke Git Bash mein paste karein:
- `git remote add origin <aapka-github-repo-link>`
- `git push -u origin main`

- Browser mein login confirm karte hi aapki saari Windows files GitHub par live dikhne lagengi.

### Chapter 10: Data Analyst Special — Portfolio aur Team Workflow

- **Large Files ko Rokna (`.gitignore`):** GitHub par badi CSV/Excel files (100MB+) upload nahi karni chahiye. Ek `.gitignore` file banakar usmein `*.csv` ya `*.xlsx` likh dein taaki sirf code upload ho, heavy raw data nahi.
- **Project Explain Karna (`README.md`):** Har repository mein ek `README.md` file banayein jismein likhein ki project kis dataset par hai aur aapne kya insights nikale.
- **Team Collaboration:** Jab kisi team ke saath kaam karein, toh **Pull Request (PR)** ke zariye code review karwayein aur dusron ke changes apne Windows laptop par lane ke liye `git pull origin main` ka use karein.
