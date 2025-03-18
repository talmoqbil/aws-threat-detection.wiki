Welcome to the aws-threat-detection wiki!

So, since the goal is to detect unauthorized activity in an AWS environment using various aws services such as CloudTrail, Lambda, etc., I'll log my notes here every now and then for the sake of reminding myself the implementation of this endeavor so that expansion/inspiration on/from this project can be easier.

I'll try my best to make this a free-tier project but knowing how easily you can be billed I can't guarantee you won't lose a dollar or two 😆 .

1. Create a trail from CloudTrail.
- Important because you can use this service for governance, compliance, and auditing needs.
- Specifically, you can capture, store, act on, review activity happening on the account.
- Ensure you enabling integration for real-time monitoring

2. Create a Lambda function for threat detection (analyze logs for unusual activity)
- ensure execution role has basic lambda permissions

3. Add IAM permissions
- Go to your roles in IAM service and attach the following policies to the lambda role:
3.1. AWSLambdaBasicExecutionRole
3.2. CloudWatchLogsFullAccess
3.3. AmazonS3ReadOnlyAccess

4. Add the Python script in the lambda function (check repo). The function scans cloudtrail logs for risky IAM actions like: deleting buckets, create user, attach role, etc.
- Don't forget to save and deploy the code.

5. Set up an SNS Alert System