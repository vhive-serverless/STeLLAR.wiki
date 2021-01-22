For basic benchmarking, all steps below are required:
1. Create an AWS account.
2. **Permissions for the Lambda functions:** IAM console -> Roles -> Create Role -> Lambda -> Enter name (e.g., `LambdaProducerConsumer`) and select both AWSLambdaBasicExectionRole (for logging) and AWSLambdaRole  (for triggering other lambdas in a chain, if applicable). Take note of this role's ARN (e.g., `arn:aws:iam::12-DIGIT-NUMBER:role/LambdaProducerConsumer`). Replace the value of constant `lambdaExecutionRole` in `src/setup/deployment/connection/amazon/deploy.go` with this role ARN, and constant `UserARNNumber` with the 12-DIGIT-NUMBER.
3. **Permissions for the client:** IAM console -> Users -> Create User. 
4. **Local access for the client:** IAM console -> Users -> Summary -> Security credentials -> Create access key. Take note of your Access key ID (e.g., `AKIAU4EZSQEM3S42BXY5`) and Secret access key (e.g., `vAbqZTA3MpxctAi4zvS5QW4Qvvhpkg53lALgDUDV`). Configure your local AWS CLI by running `aws configure` and using your Access key ID and Secret access key. The default region name used in the client is `us-west-1`.

To enable [deployment via container images](https://docs.aws.amazon.com/lambda/latest/dg/images-create.html#images-create-1):
1. Create a private Amazon ECR repository with name `vhive-bench`.
2. IAM console -> Users. Select your user created in step 2 and attach the `AmazonEC2ContainerRegistryFullAccess` permission policy to it.