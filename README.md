# Playwright Learning

A shared repository for practicing [Playwright](https://playwright.dev/) automation testing. Each day has its own folder containing exercises, and everyone contributes their own solutions in a personal subfolder via pull requests.

## 📁 Repository Structure

Exercises are organized by date, using the format `DD-MM-YY`. Inside each day's folder, every contributor creates their **own subfolder** (e.g., using their name or GitHub username) to do the exercise.

```
playwright_learning/
├── 01-12-26/
│   ├── diendoan/
│   │   └── ...exercise files
│   └── quyentran/
│       └── ...exercise files
├── 02-12-26/
│   ├── diendoan/
│   └── quyentran/
└── README.md
```

> Example: Today is **01-12-26**, so you would create a folder like `01-12-26/<your-name>/` and do the exercise inside it.

## 🚀 Getting Started

### 1. Prerequisites

- [Node.js](https://nodejs.org/) (v16 or later recommended) installed on your machine.
- [Git](https://git-scm.com/) installed on your machine.
- A [GitHub](https://github.com/) account.

### 2. Install Playwright

You can install Playwright in two ways:

**Option A: Quick install (recommended for a new project)**

```bash
npm init playwright@latest
```

This will walk you through setup (TypeScript/JavaScript, test folder name, GitHub Actions, browsers to install, etc.) and install everything needed.

**Option B: Manual install (if adding to an existing project)**

```bash
npm install -D @playwright/test
npx playwright install
```

`npx playwright install` downloads the required browser binaries (Chromium, Firefox, WebKit).

### 3. Verify the Installation

Run the example test (if generated) to confirm everything works:

```bash
npx playwright test
```

Open the HTML report to see results:

```bash
npx playwright show-report
```

## 🔧 How to Contribute Your Exercises

Follow these steps every time you want to work on an exercise:

### Step 1: Clone the repository

```bash
git clone https://github.com/doandien015/playwright_learning.git
cd playwright_learning
```

### Step 2: Create your own branch

Use a descriptive branch name, e.g. `<your-name>` or `<your-name>-exercise`:

```bash
git checkout -b diendoan
```

### Step 3: Create your folder for the day

Navigate (or create, if it doesn't exist) the folder for today's date, then create your own subfolder inside it:

```bash
mkdir -p 01-12-26/diendoan
```

Do your exercise inside `01-12-26/diendoan/`.

### Step 4: Commit your changes

```bash
git add 01-12-26/diendoan
git commit -m "Add Dien's exercise for 01-12-26"
```

### Step 5: Push your branch

```bash
git push origin diendoan
```

### Step 6: Create a Pull Request

1. Go to the repository on GitHub.
2. You'll see a prompt to create a Pull Request (PR) for your recently pushed branch — click **Compare & pull request**.
3. Fill in a clear title and description of what you did.
4. Submit the PR for review.
5. Once approved, it will be merged into `main`.

## ✅ Contribution Rules

- **One folder per day, one subfolder per person.** Don't edit other people's folders.
- **Branch per exercise/day.** Don't commit directly to `main`.
- Keep commits small and descriptive.
- Make sure your code runs (`npx playwright test`) before opening a PR.
- Be respectful in PR reviews and discussions — we're all here to learn! 🎉

## 📚 Useful Playwright Resources

- [Official Documentation](https://playwright.dev/docs/intro)
- [API Reference](https://playwright.dev/docs/api/class-playwright)
- [Playwright GitHub Repo](https://github.com/microsoft/playwright)

Happy testing! 🚀

