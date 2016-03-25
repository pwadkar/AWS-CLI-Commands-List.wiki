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

**--Creating location specific s3 bucket**
 aws s3api create-bucket --bucket my-bucket --region us-west-2 --create-bucket-configuration LocationConstraint=us-west-2

**---Policy to be added to teh S3 Bucket using add Policy option**

{
	"Version": "2012-10-17",
	"Statement": [{
		"Action": "s3:GetBucketAcl",
		"Effect": "Allow",
		"Resource": "arn:aws:s3:::xxx-cw-logs1",
		"Principal": {
			"Service": "logs.us-west-2.amazonaws.com"
		}
	}, {
		"Action": "s3:PutObject",
		"Effect": "Allow",
		"Resource": "arn:aws:s3:::xxx-cw-logs1/*",
		"Condition": {
			"StringEquals": {
				"s3:x-amz-acl": "bucket-owner-full-control"
			}
		},
		"Principal": {
			"Service": "logs.us-west-2.amazonaws.com"
		}
	}]
}

**Once you create a s3 bucket with a region you will have to create a export task using below script or from Console you can export the data for a date range**


PS C:\Program Files\Amazon\AWSCLI> aws logs create-export-task --task-name "my-log-group-09-10-2015" --log-group-name "Converter-Custom" --from 1458751320 --to 1458782700 --destination "mdt-cw-logs1" --destination-prefix "exportcw"

{
    "taskId": "f1481131-9175-4183-a905-ee6841ff6501"
}