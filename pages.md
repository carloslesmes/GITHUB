---
title: Creación de Páginas Web con GitHub Pages
subtitle: Pasos
author: Carlos Lesmes
institute: "USTA"
date: "09/11/2025"
format:
  html:
    embed-resources: true
    toc: true
    theme:
      light: flatly
      dark: darkly
lang: es
---

1. Cree un repositorio en GitHub:
Usted necesita un repositorio en Github para alojar sus archivos web. Cree un repositorio en su cuenta con su nombre de usuario de Github: `usuario.github.io`. 
Suba sus archivos web (HTML, CSS, JavaScript, images, etc.), asegurese que son archivos estáticos y que estén en la rama principal (main branch) de su repositorio. Generalmente su página web principal debe ser `index.html`.

2. Configure GitHub Pages:
Navigate to your repository settings: On GitHub, go to your repository and click on the "Settings" tab.
Access the Pages section: In the "Code and automation" section of the sidebar, click on "Pages." 
Choose a publishing source: Under "Build and deployment," you have two main options:
Deploy from a branch: This is the simplest method. Select the branch containing your website files (usually main or master) and optionally a folder (e.g., /docs). GitHub will automatically build and deploy your site when you push changes to that branch.
GitHub Actions: For more complex build processes or custom deployments, you can use a GitHub Actions workflow. Select "GitHub Actions" as the source and either choose a starter workflow or create a custom one to define your build and deployment steps.

3. Verify and Access Your Site:
Wait for deployment: After configuring the publishing source, GitHub Pages will begin building and deploying your site. This may take a few minutes.
Access your site: Once deployed, your site will be accessible at:
username.github.io (for personal/organization sites)
username.github.io/repository_name (for project sites)

4. Update Your Site:
To update your published site, simply push changes to the configured publishing branch in your repository. GitHub Pages will automatically redeploy the updated content.

5.

