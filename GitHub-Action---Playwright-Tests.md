This GitHub Action runs a basic set of Playwright tests against the [SSW Rules](https://www.ssw.com.au/rules/) site. It helps ensure the site is still serving expected content and structure — like history tracking and metadata for rule pages.

### 🔁 When It Runs

- On **pull requests to `main`**
    
- When a **`release/*` branch is created**
    
  
### 🧪 What It Tests

There are currently two tests:

#### 1. `history.json` endpoint check

Ensures that `https://www.ssw.com.au/rules/history.json` returns a successful response (`200 OK`).

#### 2. Metadata check on a random rule

- Loads 50 of the latest rules
    
- Randomly picks one
    
- Clicks into it and confirms the rule page shows a **"See history"** section  