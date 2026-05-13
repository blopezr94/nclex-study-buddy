# NCLEX Study Buddy

AI-powered NCLEX-style question practice for nursing students. Generates unlimited questions across all 6 NCLEX question types using your own Anthropic API key.

## Question Types
- Multiple Choice (MCQ)
- Select All That Apply (SATA)
- Matrix / Multiple Response
- Bow-tie
- Fill-in-the-Blank (Cloze)
- Unfolding Case Study (3-part)

## Features
- **Tutor Mode** — rationale, per-option explanations, and question analysis after each answer
- **Exam Mode** — timed, no feedback until review
- Topic auto-tagging and performance breakdown by specific clinical concept
- Session history and score trending
- Highlight tool, calculator, flag for review
- Dark mode

## Setup

### 1. Get an Anthropic API Key
Go to [console.anthropic.com](https://console.anthropic.com), create an account, and generate an API key. You'll need to add a payment method — typical usage costs a few cents per session.

### 2. Deploy to GitHub Pages

1. Create a new GitHub repository (can be private or public)
2. Upload `index.html` to the repository root
3. Go to **Settings → Pages**
4. Under **Source**, select **Deploy from a branch**
5. Choose **main** branch, **/ (root)** folder
6. Click **Save**
7. Your app will be live at `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME`

### 3. Use the App
- Visit your GitHub Pages URL
- Click the **key icon** in the top right on the home screen
- Enter your Anthropic API key (starts with `sk-ant-`)
- The key is stored only in your browser's localStorage — it never touches any server other than Anthropic's

## Privacy & Security
- Your API key is stored in `localStorage` on your device only
- All API calls go directly from your browser to `api.anthropic.com`
- No data is collected, logged, or transmitted anywhere else
- Session history is stored in `localStorage` on your device

## Cost
Using `claude-sonnet-4-6`. Approximate costs:
- ~$0.003–0.006 per question generated
- A 10-question session ≈ $0.03–0.06
- A typical study month of daily sessions ≈ $1–3

## Local Development
Just open `index.html` in any modern browser. No build step, no dependencies.
