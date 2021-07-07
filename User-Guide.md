# Gosh - GitOps Shell - User Guide

## Installation

Just download the binary for you platform from the [latest release](https://github.com/ndriessen/gosh/releases/latest) from GitHub

## Docker
Or you can run any gosh command using the official image
```
docker run -rm -v .:/workdir gcr.io/ndriessen/gosh:latest 
```

## Creating a deployment repository

GitOps needs a GIT repo to store deployment state, Gosh can help you setup one easily
1. Create a new empty GIT repository on your GIT provider platform, I will be using GitHub as an example
1. Create a Personal access token (PAT), with org:read and repo:status at least (or alternative on your provider)
1. Base64 encode your PAT using `echo -n <your-PAT> | openssl base64`
1. Configure authentication, create `~/.gosh/config.yml` with following content:
```yaml
Auth:
  Type: basic
  User: ndriessen
  Pass: your-base64-encoded-personal-access-token
```
1. Go to an **empty** directory on your local machine where you want to clone and initialise the deployment repo
1. Run `gosh init new https://github.com/ndriessen/deployment-repo.git`
1. Commit and push your changes and you are ready to start

> If you prefer to use SSH, you can also do that. Configure the SSH key for Gosh to use instead, and use an SSH clone URL. Run `gosh config` for more info

### Create stages and apps

Although stages are optional, they are very useful if you are deploying many different components
You could create some initial stages to track versions through their dev lifecycle, e.g.:
```shell
gosh create stage alpha
gosh create stage beta
gosh create stage stable
```
And of course, you should define some applications that you want to deploy
```shell
gosh create app --group my-product web-ui
gosh create app -g my-product backend1
gosh create app -g ops monitoring
gosh create app -g ops logging
```

### Update versions from your CI pipeline
When you are ready to deploy your app, update your app version
You can use the Gosh docker image `gcr.io/ndriessen/gosh:latest` or just use the binary and run shell commands
In either case, you can simply update versions using
```shell
gosh update version --stage alpha web-ui 1.1.2
gosh update version --stage stable web-ui 1.0.1
```



