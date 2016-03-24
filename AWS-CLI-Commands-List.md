Starting with AWS Cli first configure AWS Cli using below command so that you get connect to your account, enter key id and access key and region and the output format

1. if **aws** command does not work then you can use **.\aws**

* .\aws configure

AWS Access Key ID [****************HNZQ]:
AWS Secret Access Key [****************FJkH]:
Default region name [us-west-2]:
Default output format [json]:

2. for S3 count either take all the values to the txt and then count or best way is to use the below line which makes a call to s3api and get the count

* .\aws s3 ls s3://ebs-deploybles > list.txt

//s3api gives perfect count
* aws s3api list-objects --bucket ebs-deploybles --query "[length(Contents[])]"