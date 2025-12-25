## Create a bucket

aws s3 mb s3://metadata-fun-ab-12445

### Create a new file

echo "Hello Mars" > hello.txt

## Upload file with metadata

aws s3api put-object --bucket  metadata-fun-ab-12445 --key hey.txt --body hello.txt --metadata Planet=Mars

## Get Metadata through head object

aws s3api head-object --bucket  metadata-fun-ab-12445 --key hey.txt 

## Cleanup

aws s3 rm  s3://metadata-fun-ab-12445/hey.txt
aws s3 rb  s3://metadata-fun-ab-12445