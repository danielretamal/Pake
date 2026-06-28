# Pake GitHub Actions Builder

This repository is set up to build custom desktop applications from web pages using **Pake** and GitHub Actions.

## How to use

1. Go to the **Actions** tab of this repository on GitHub.
2. Select **Build App With Pake CLI** from the list of workflows.
3. Click **Run workflow** and fill in the required inputs:
   - **App Name**: The name of your app (e.g. `ChatGPT`).
   - **App URL**: The web address (e.g. `https://chatgpt.com`).
   - **Width / Height**: Resolution dimensions.
   - **Icon URL**: Link to a `.png` or `.ico` file.
4. Download the generated binaries from the **Artifacts** section at the bottom of the completed action run.
