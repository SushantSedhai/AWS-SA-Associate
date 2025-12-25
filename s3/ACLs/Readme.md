## Create a new bucket

```sh
aws s3api create-bucket --bucket acl-example-ab-sushant --create-bucket-configuration LocationConstraint="ap-south-1" 
```

## Turn of Block Public Access for ACLs

```sh
aws s3api put-public-access-block \
--bucket acl-example-ab-sushant \
--public-access-block-configuration "BlockPublicAcls=false,IgnorePublicAcls=false,BlockPublicPolicy=true,RestrictPublicBuckets=true"
```

```sh
aws s3api get-public-access-block --bucket acl-example-ab-sushant
```

## Change Bucket Ownership


```sh
aws s3api put-bucket-ownership-controls \
--bucket acl-example-ab-sushant \
--ownership-controls="Rules=[{ObjectOwnership=BucketOwnerPreferred}]"
```

## Change ACLs to allow for a user in another AWS Account

```sh
aws s3api put-bucket-acl \
--bucket acl-example-ab-sushant \
--access-control-policy file:///workspace/AWS-SA-Associate/s3/ACLs/policy.json
```

## Access Bucket from other account

```sh
touch bootcamp.txt
aws s3 cp bootcamp.txt s3://acl-example-ab-sushant
aws s3 ls s3://acl-example-ab-sushant
```

## Cleanup

```sh
aws s3 rm s3://acl-example-ab-sushant/bootcamp.txt
aws s3 rb s3://acl-example-ab-sushant
```