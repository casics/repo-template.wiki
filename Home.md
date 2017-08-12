This repository ([repo-template](https://github.com/casics/repo-template)) is a template for creating new repositories on GitHub. The basic process for using this template is:

    git clone git@github.com:casics/repo-template.git NEW_REPO_NAME
    cd NEW_REPO_NAME
    /bin/rm -rf .git
    git init

After that, follow your normal procedure for adding the repository to GitHub. Typically this means creating the repository on GitHub, copying the repo URL, and issuing the following command

    git remote add origin NEW_REPO_ON_GITHUB
