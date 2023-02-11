
## Table of Contents

<!-- vim-markdown-toc GFM -->

- [Before start](#before-start)
- [Configure port setting](#configure-port-setting)
- [Setup Google Cloud SDK with Brew](#setup-google-cloud-sdk-with-brew)
- [Build Docker locally](#build-docker-locally)
- [Get Google Cloud Platform's project ID](#get-google-cloud-platforms-project-id)
- [Deploy to Google Cloud Run](#deploy-to-google-cloud-run)
- [Deploy the pushed image to Cloud Run](#deploy-the-pushed-image-to-cloud-run)

<!-- vim-markdown-toc -->

> References:
>
> [Create a Front App immediately with Next.js on Google Cloud Run](https://itnext.io/create-a-front-app-immediately-with-next-js-on-google-cloud-run-d0cfde795ce3)

## Before start

1. Check for prerequisites

> prerequisite:
>
> 1. Next.js app with Dockerfiles
> 2. Google Cloud Platform Account [Google Cloud Platform](https://cloud.google.com/)
> 3. Docker [brew docker](https://formulae.brew.sh/formula/docker)

2. [Optional] Update setting if local machine is Apple silicone, Above M1
   MacBook.

> Check for [Dockerfile](https://github.com/tpAtalas/tp-next-todos/blob/master/Dockerfile)

- add `--platform linux/amd64` flag to the Dockerfile.

```bash
# Example
# from
FROM node:18-alpine AS deps
# to
FROM --platform=linux/amd64 node:18-alpine AS deps
```

- enable `buildx`

> `buildx` enables to build image for other architecture such as amd64
>
> More Info: [How to install and enable buildx](https://docs.docker.com/build/install-buildx/)

```bash
# if using Docker Deskop set true on experimental
...
},
  "experimental": true,
...
```

## Configure port setting

1. Go to your next.js app
2. go to `package.json`
3. set the PORT as shown below:

```json
  "scripts":
  {
    "dev": "next dev",
    "build": "next build",
    "start": "next start -p $PORT"
  }
```

> NOTE:
> if you want to run the production build:
>
> ```bash
> # PORT=8080 yarn start
> npm run start -p 8080
>
> # run Docker bulid
> docker run -e PORT=8080 -p 3000:8080 next-app
> ```

## Setup Google Cloud SDK with Brew

1. Install SDK with brew

> You can alternatively follow the Google's official installation guide:
>
> [Install the gcloud CLI](https://cloud.google.com/sdk/docs/install)

```bash
brew install --cask google-cloud-sdk
```

2. Find the location of `google-cloud-sdk`

```bash
find / -name google-cloud-sdk 2>/dev/null
# it must be:
# .../Caskroom/google-cloud-sdk/<version>/google-cloud-sdk/install.sh
```

3. Run install

```bash
/System/Volumes/Data/opt/homebrew/Caskroom/google-cloud-sdk/latest/google-cloud-sdk/install.sh
```

## Build Docker locally

```bash
# docker build <PATH> -t <REPO_NAME>:<TAG>
docker build . -t example-project:latest
```

## Get Google Cloud Platform's project ID

1. Go to [GCP](https://console.cloud.google.com)
2. Select project from dropdown next to Google Cloud Logo
3. Check your project ID [See the example](https://help.scalegrid.io/docs/cloud-profile-gcp-setup)

> NOTE:
>
> I will use `this-is-my-project-ID` as example project ID

## Deploy to Google Cloud Run

1. Create a different namespace docker image tag

```bash
# docker tag <SOURCE_REPO_NAME> gcr.io/<GCP_PROJECT_ID>/<GCR_REPO_NAME>:<GCR_TAG>
docker tag example-project:latest gcr.io/this-is-my-project-ID/example-project:latest
```

2. Create Google Container Registry `CredHelper`

```bash
gcloud auth configure-docker
```

[optional] Credential Error

> unauthorized: You don't have the needed permissions to perform this operation, and you may have invalid credentials. To authenticate your request, follow the steps in: <https://cloud.google.com/container-registry/docs/advanced-authentication>

```bash
# login to Google Cloud Platform
gcloud auth login
```

```bash
# chnage project ID if necssary
gcloud config set project [PROJECT_ID]
# check the current project ID
gcloud config get-value project
```

3. Push the docker image to Google Container Registry (GCR)

```bash
# push to GCR
docker push gcr.io/this-is-my-project-ID/example-project:latest
```

## Deploy the pushed image to Cloud Run

> Checkout regions and zone of GCP
>
> [GCP Regions and zones](https://cloud.google.com/compute/docs/regions-zones)

```bash
# deploy to GCR
# gcloud run deploy --image gcr-io/[project ID]/[docker-image tag] --project [project ID] platform managed --region [region such as us-central1]--image --allow-unauthenticated

gcloud run deploy --image gcr.io/this-is-my-project-ID/example-project:latest --project this-is-my-project-ID --platform managed --region us-central1 --allow-unauthenticated

# enter service name if asked.
# new service will be created as shown below
example-project-app01

# login if asked
```
