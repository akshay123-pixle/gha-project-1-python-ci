# Project 1 – Python CI with GitHub Actions

Every time you push code, GitHub automatically runs the tests on Python 3.11 **and** 3.12.

```
project-1-python-ci/
├── .github/workflows/ci.yml   ← the pipeline
├── src/calculator.py          ← the app
├── tests/test_calculator.py   ← the tests
└── requirements.txt           ← pytest
```

## Run locally first (optional)
```bash
pip install -r requirements.txt
pytest -v
```

## Push to GitHub
1. On github.com → **New repository** → name: `gha-project-1-python-ci` → **Public** → don't add a README → Create.
2. In a terminal, inside this folder:
   ```bash
   git init
   git add .
   git commit -m "first GitHub Actions pipeline"
   git branch -M main
   git remote add origin https://github.com/<your-username>/gha-project-1-python-ci.git
   git push -u origin main
   ```
3. Open the repo → **Actions** tab → you'll see "Python CI" running with **2 jobs** (3.11 and 3.12).

## Practice tasks
1. ✅ Push and watch it go green.
2. ❌ **Break it:** change `return a + b` to `return a - b` → push → watch it fail → read the error in the logs → fix it → push again.
3. ➕ Add `"3.13"` to the matrix → now 3 jobs run.
4. ▶️ Use the **Run workflow** button (from `workflow_dispatch`) to run it without a commit.
5. 🔀 Create a branch, change something, open a **pull request** → the checks run on the PR page.
