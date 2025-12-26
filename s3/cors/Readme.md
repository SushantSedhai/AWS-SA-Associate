# Create Website 1

## Create a bucket

```sh
aws s3 mb s3://cors-fun-ab-sushant
```

## Change block public access

```sh
aws s3api put-public-access-block \
--bucket cors-fun-ab-sushant \
--public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=false,RestrictPublicBuckets=false"
```

## Create a bucket policy

```sh
aws s3api put-bucket-policy --bucket cors-fun-ab-sushant --policy file://bucket-policy.json
```

## Turn on static website hosting

```sh
aws s3api put-bucket-website --bucket cors-fun-ab-sushant --website-configuration file://website.json
```

## Upload our index.html file and include a resource that would be cross-origin

aws s3 cp index.html s3://cors-fun-ab-sushant

## View the website and see if the index.html is there.

http://cors-fun-ab-sushant.s3-website.ap-south-1.amazonaws.com


# Create Website 2

```sh
aws s3 mb s3://cors-fun2-ab-sushant
```

## Change block public access

```sh
aws s3api put-public-access-block \
--bucket cors-fun2-ab-sushant \
--public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=false,RestrictPublicBuckets=false"
```

## Create a bucket policy

```sh
aws s3api put-bucket-policy --bucket cors-fun2-ab-sushant --policy file://bucket-policy2.json
```

## Turn on static website hosting

```sh
aws s3api put-bucket-website --bucket cors-fun2-ab-sushant --website-configuration file://website.json
```

## Upload our javascript file

aws s3 cp hello.js s3://cors-fun2-ab-sushant

## Create API Gateway with mock response and then test the endpoint


curl -X POST -H "Content-Type: application/json" https://z3khcrs1yh.execute-api.ap-south-1.amazonaws.com/prod/hello


## Set CORS on our bucket

aws s3api put-bucket-cors --bucket cors-fun-ab-sushant --cors-configuration file://cors.json