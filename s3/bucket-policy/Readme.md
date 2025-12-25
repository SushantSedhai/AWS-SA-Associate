## Create a bucket

aws s3 mb s3://bucket-policy-example-ab-sushant

## Create bucket policy

aws s3api put-bucket-policy --bucket bucket-policy-example-ab-sushant --policy file://policy.json

# In the other account access the bucket

touch bootcamp.txt
aws s3 cp bootcamp.txt s3://bucket-policy-example-ab-sushant
aws s3 ls s3://bucket-policy-example-ab-sushant


## Cleanup

aws s3 rm s3://bucket-policy-example-ab-sushant/bootcamp.txt
aws s3 rb s3://bucket-policy-example-ab-sushant
