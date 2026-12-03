# GitHub upload and Vercel deployment

This folder is the consolidated v0.4.1 project. It includes the current game source, configuration, character artwork, and documentation.

## Upload to the existing GitHub repository
1. Extract `SHERU_BHAI_INDIAN_EMPIRE_v0.4.1_GITHUB_UPLOAD.zip` on your computer.
2. Open the extracted `sherubhai-indian-empire` folder.
3. Open your GitHub repository: https://github.com/yuvrajbajaj38/sherubhai-indian-empire
4. Choose **Add file → Upload files**.
5. Select the contents inside the extracted project folder (including `index.html`, `assets`, `README.md`, `vercel.json`, and the other files). Do not upload the ZIP itself.
6. Wait for all files to finish uploading, enter a commit message such as `Upload v0.4.1 consolidated game build`, then click **Commit changes**.
7. If GitHub asks whether to replace existing files, choose the option that updates/replaces them. Keep the folder structure intact.

## Deploy on Vercel
If the GitHub repository is already connected to the Vercel project, committing to `main` should trigger a deployment automatically. Otherwise, open Vercel, import the GitHub repository, and deploy it with the project root set to the repository root.

## Important
- Deploy the **contents** of this folder at the repository root, not an extra nested folder.
- The game is a v0.4.1 prototype. Read `FEATURE_STATUS.md` for implemented features and limitations.
- The character reference sheets are included, but they are not rigged/animated 3D character models.
