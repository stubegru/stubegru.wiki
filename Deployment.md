## Deploy Workflow

Stubegru itself does not offer any built in tools for deploying the software on a server. We use [git-ftp](https://git-ftp.github.io/) for deployment, so you can find `.git-ftp-ignore` and `.git-ftp-include` files in the repo's root folder.
## Versioning and Caching

Caching resources can be a problem when updating a browser based application. To handle this, stubegru always adds `?version=APPLICATION_VERSION` to the url, when requesting module's files.
To set the `APPLICATION_VERSION` you can add a file called `.version` in the project root containing a single line with the version id (e.g. you could use the current commit id). You could also build some automation (e.g. with [git-ftp hooks](https://gist.github.com/superjojo140/97d06c4c46f8d50f251a83cc2397b68c)) that auto updates the version in that file.