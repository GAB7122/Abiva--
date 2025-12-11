# How to Deploy to Vercel

You can deploy this website to Vercel in a few simple steps.

## Option 1: Using Vercel CLI (Recommended)

1.  **Install Vercel CLI** (if you haven't already):
    Open your terminal and run:
    ```bash
    npm install -g vercel
    ```

2.  **Login to Vercel**:
    ```bash
    vercel login
    ```
    Follow the instructions to log in via your browser.

3.  **Deploy**:
    Run the following command in this directory:
    ```bash
    vercel
    ```
    - Set up and deploy? **Y**
    - Which scope? (Select your account)
    - Link to existing project? **N**
    - Project name? (Press Enter or type a name)
    - In which directory is your code located? (Press Enter for `./`)
    - Want to modify these settings? **N**

    Your site will be deployed! You'll get a production URL (e.g., `https://your-project.vercel.app`).

4.  **Redeploying**:
    When you make changes, just run:
    ```bash
    vercel --prod
    ```

## Option 2: Using Git (GitHub/GitLab/Bitbucket)

1.  Initialize a Git repository in this folder:
    ```bash
    git init
    git add .
    git commit -m "Initial commit"
    ```
2.  Push this repository to GitHub, GitLab, or Bitbucket.
3.  Go to the [Vercel Dashboard](https://vercel.com/dashboard).
4.  Click **"Add New..."** -> **"Project"**.
5.  Import your Git repository.
6.  Vercel will automatically detect the static site and deploy it.

## Option 3: Manual Upload

1.  Install the [Vercel CLI](https://vercel.com/cli).
2.  Run `vercel` and follow the prompts.

# How to Deploy to Render

Render is a great alternative for hosting static sites.

## Option 1: Connect Git Repository (Recommended)

1.  **Push your code to GitHub/GitLab/Bitbucket**.
2.  **Sign up/Log in to [Render](https://dashboard.render.com/)**.
3.  Click **"New +"** and select **"Static Site"**.
4.  Connect your repository.
5.  **Configure the service**:
    - **Name**: Choose a name for your site.
    - **Branch**: `main` (or master).
    - **Root Directory**: Leave empty (or `./`).
    - **Build Command**: Leave empty (since this is pure HTML/CSS).
    - **Publish Directory**: `./` (or just dot).
6.  Click **"Create Static Site"**.

## Option 2: Blueprints (Infrastructure as Code)

1.  Push your code to a Git repository including the `render.yaml` file I created.
2.  In Render Dashboard, click **"New +"** -> **"Blueprint"**.
3.  Connect your repository.
4.  Render will automatically detect the configuration in `render.yaml` and deploy your site.
