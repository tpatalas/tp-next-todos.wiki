
> Secret Manager allows you to store, manage, and access secrets as binary blobs or text strings. With the appropriate permissions, you can view the contents of the secret.
>
> More Info: [Secret Manager conceptual overview](https://cloud.google.com/secret-manager/docs/overview)

## Table of Contents

<!-- vim-markdown-toc GFM -->

- [How to create Secret Manager and add secret value to Secret Manager](#how-to-create-secret-manager-and-add-secret-value-to-secret-manager)
- [How to update secret during deployment to Google Cloud Run](#how-to-update-secret-during-deployment-to-google-cloud-run)
- [How to delete the Secret from Secret Manager](#how-to-delete-the-secret-from-secret-manager)

<!-- vim-markdown-toc -->

## How to create Secret Manager and add secret value to Secret Manager

1. Go to your project
2. Create a secret to Secret Manager

```bash
# gcloud secrets create [secret_name] --replication-policy="automatic"
gcloud secrets create example-secrets --replication-policy="automatic"
```

3. Add a secret value with file

> the file must contain the value only

```bash
# gcloud secrets versions add [secret_name] --data-file=[file_name]
gcloud secrets versions add example-secrets --data-file=secret-mongodb-uri
```

## How to update secret during deployment to Google Cloud Run

```bash
# you may run this command while deploying
# --update-secrets ENVIRONMENT_VARIABLE_NAME=SECRET_NAME:VERSION
gcloud run deploy \
  --update-secrets MONGODB_URI=example-secrets:latest
```

## How to delete the Secret from Secret Manager

1. Check the current secret

```bash
gcloud secrets list
```

2. Delete the secret

```bash
# gcloud secrets delete SECRET_NAME
gcloud secrets delete example-secret
```
