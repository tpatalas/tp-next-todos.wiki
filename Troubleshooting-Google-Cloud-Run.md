
<!-- vim-markdown-toc GFM -->

- [Connection issue with MongoDB Atlas (Dedicated Tier) and Google Cloud Run](#connection-issue-with-mongodb-atlas-dedicated-tier-and-google-cloud-run)
  - [Issue](#issue)
  - [Causes](#causes)
  - [Solution](#solution)
    - [VPC peering between Google Cloud Platform and MongoDB Atlas and whitelist IP on MongoDB Atalas](#vpc-peering-between-google-cloud-platform-and-mongodb-atlas-and-whitelist-ip-on-mongodb-atalas)
      - [1. Initiate Peering in MongoDB Atlas](#1-initiate-peering-in-mongodb-atlas)
      - [2. Initiate Peering in Google Cloud Platform](#2-initiate-peering-in-google-cloud-platform)
      - [3. Whitelist Private IP ranges](#3-whitelist-private-ip-ranges)
- [Connection issue with MongoDB Atlas (Serverless Tier) and Google Cloud Run](#connection-issue-with-mongodb-atlas-serverless-tier-and-google-cloud-run)
  - [Issue](#issue-1)
  - [Cause](#cause)
  - [Solution](#solution-1)
    - [Assign Static IP to CloudRun](#assign-static-ip-to-cloudrun)
      - [1. Create a subnetwork](#1-create-a-subnetwork)
      - [2. Create a Serverless VPC Access connector](#2-create-a-serverless-vpc-access-connector)
      - [3. Configuring network address translation (NAT)](#3-configuring-network-address-translation-nat)
      - [4. Routing Cloud Run traffic through VPC network](#4-routing-cloud-run-traffic-through-vpc-network)

<!-- vim-markdown-toc -->

## Connection issue with MongoDB Atlas (Dedicated Tier) and Google Cloud Run

> This only works for `Dedicated Tier plans` and `free tier` or `shared tier` may add
> `0.0.0.0/0` to the `Network Access`, but this may pose the security issue and is not
> the recommended solution.

#### Issue

Google Cloud Run is unable to connect to MongoDB.

> Example of the common Error Message:
>
> MongoNetworkError: connection 1 to 22.199.200.204:27017 closed

#### Causes

MongoDB Atalas does not allow the Network Access to the database. The CloudRun
as serverless service does not have static IP address, but only dynamic IP
address unless static IP is assigned through another Load Balancing or VPC
Connector.

#### Solution

##### VPC peering between Google Cloud Platform and MongoDB Atlas and whitelist IP on MongoDB Atalas

> VPC peering in MongoDB Atlas is a feature that allows you to connect Virtual Private Cloud (VPC) within a single Region. This allows you to securely and privately access your MongoDB Atlas cluster from resources within another VPC.

###### 1. Initiate Peering in MongoDB Atlas

1. Login to [MongoDB Atalas web console](https://account.mongodb.com/account/login).
2. Navigate to the Security tab and click on the `Network Access` option on the
   left panel.
3. Click `Peering` tab and click `ADD PEERING CONNECTION` in the top-left corner.
4. Click `Google Cloud` and `Next`.
5. Add `Project ID`, which is found on the Google Cloud Console.
6. Add VPC Name of Google Cloud Console, which is found on the `GCP` > `VPC
network` > `VPC networks`. The default name of VPC Name is `default`.
7. The current Atalas CIDR is autofilled, but it is likely `192.168.0.0/16`.
   Then, Click `initiate Peering`.
8. You may wait or comeback to copy and save the `Atlas GCP Project ID`, `Atlas VPC
Name`, and `Atlas CIDR` for next steps.

###### 2. Initiate Peering in Google Cloud Platform

1. Go to [Google Cloud Console Network Peering](https://console.cloud.google.com/networking/peering) or `Google Cloud` > `VPC netowkr` > `VPC network peering`.
2. Click `CREATE CONNECTION` > `CONTINUE`.
3. Name the peering connection on Name input, such as `mongodb-atlas-peering`,
   on the `Name`.
4. Select `default` on the dropdown of `Your VPC network`.
5. Select `In another project` on `Peered VPC network`.
6. Enter `Project ID` with `Atals GCP Project ID`, which you have copied from 'Initial Peering in
   MongoDB Atlas'.
7. Enter `VPC network name` with `Atlas VPC Name`, which is also copied from
   previous steps.
8. Click `CREATE` and wait.

###### 3. Whitelist Private IP ranges

> GCP networks generated in auto-mode use a CIDR range of 10.128.0.0/9

1. Go to `IP Access List` tab and click `ADD IP ADDRESS`.
2. Add `10.128.0.0/9` IP Address ranges then `Confirm`.

## Connection issue with MongoDB Atlas (Serverless Tier) and Google Cloud Run

#### Issue

Google Cloud Run is unable to connect to MongoDB.

> Example of the common Error Message:
>
> MongoNetworkError: connection 1 to 22.199.200.204:27017 closed

#### Cause

The Cause is still same as above that 3 MongoDB Atlas does not allow the network
access.

#### Solution

> More Info: [Static Outbound IP to CloudRun](https://cloud.google.com/run/docs/configuring/static-outbound-ip)

As VPC peering only works on Dedicated tier plan on MongoDB Atlas, the static IP
must be assigned to CloudRun through VPC connector.

##### Assign Static IP to CloudRun

###### 1. Create a subnetwork

```bash
#gcloud compute networks subnets create SUBNET_NAME \
#--range=RANGE --network=NETWORK_NAME --region=REGION
gcloud compute networks subnets create example-subnet \
--range=10.124.0.0/28 --network=default --region=us-central1
```

###### 2. Create a Serverless VPC Access connector

```bash
# gcloud compute networks vpc-access connectors create CONNECTOR_NAME \
#   --region=REGION \
#   --subnet-project=PROJECT_ID \
#   --subnet=SUBNET_NAME
gcloud compute networks vpc-access connectors create example-connector \
  --region=us-central1 \
  --subnet-project=example-project-id \
  --subnet=example-subnet
```

###### 3. Configuring network address translation (NAT)

- Create a new Cloud Router

```bash
# gcloud compute routers create ROUTER_NAME \
#   --network=NETWORK_NAME \
#   --region=REGION
gcloud compute routers create example-router \
  --network=default \
  --region=us-central1
```

- Reserve Static IP

```bash
# gcloud compute addresses create ORIGIN_IP_NAME --region=REGION
gcloud compute addresses create example-ip-static --region=us-central1
```

- Create Cloud NAT gateway configs

```bash
# gcloud compute routers nats create NAT_NAME \
#   --router=ROUTER_NAME \
#   --region=REGION \
#   --nat-custom-subnet-ip-ranges=SUBNET_NAME \
#   --nat-external-ip-pool=ORIGIN_IP_NAME
gcloud compute routers nats create example-nat \
  --router=example-router \
  --region=us-central1 \
  --nat-custom-subnet-ip-ranges=example-subnet \
  --nat-external-ip-pool=example-ip-static
```

###### 4. Routing Cloud Run traffic through VPC network

> IMAGE_URL can be found on the `Google Cloud Platform` > `Cloud Run`
> click `service-name` > `REVISIONS` tab under `CONTAINERS` as `image URL`

```bash
# gcloud run deploy SERVICE_NAME \ # service name you have deployed with
#    --image=IMAGE_URL \
#    --vpc-connector=CONNECTOR_NAME \
# --vpc-egress=all-traffic
gcloud run deploy example-service-name \
   --image=docker.pkg.dev/cloudrun/container/example-app:lastest \
   --vpc-connector=example-connector \
   --region=us-central1 \
   --vpc-egress=all-traffic
```
