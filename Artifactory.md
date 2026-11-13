# Github Packages

[Github Pages](https://docs.github.com/en/packages/learn-github-packages/introduction-to-github-packages)
This has compatibility with KMM

## Cost
This is free as long as the project repository is public; otherwise, if you exceed the free limit, you will be requested to pay to use the service.

Setup 
- Tokens are needed to provide different levels of permissions
- Github Action workflows for packages access
- The package is not linked by default to a repository, you need to manually add this dependency  per project that will use this

This page explains how we will manage our packages to the artifactory,
[Packages Management](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-apache-maven-registry)

You can authenticate to GitHub Packages with Apache Maven by editing your ~/.m2/settings.xml file to include your personal access token (classic). Create a new ~/.m2/settings.xml file if one doesn't exist.

How it will be used
