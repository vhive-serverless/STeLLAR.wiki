1. Create an AWS account.
2. IAM console -> Roles -> Create Role -> Lambda -> Enter name (e.g., `LambdaProducerConsumer`) and select both AWSLambdaBasicExectionRole (for logging) and AWSLambdaExecute  (for triggering other lambdas in a chain, if applicable). Take note of this **role**'s **ARN** (e.g., `arn:aws:iam::12-DIGIT-NUMBER:role/LambdaProducerConsumer`).
3. IAM console -> Users -> Create User. Then select the user, go to Summary -> Security credentials -> Create access key. Take note of your **Access key ID** (e.g., `AKIAU4EZSQEM3S42BXY5`) and **Secret access key** (e.g., `vAbqZTA3MpxctAi4zvS5QW4Qvvhpkg53lALgDUDV`).
4. Configure your local AWS CLI by running `aws configure` and fill in with your Access key ID and Secret access key. The default region name used in the client is `us-west-1`.
5. Replace the value of constant `lambdaExecutionRole` in `src/setup/deployment/connection/amazon/deploy.go` with the role ARN from step 2.

To enable [deployment via container images](https://docs.aws.amazon.com/lambda/latest/dg/images-create.html#images-create-1):
1. IAM console -> Users. Select your user created in step 2 and attach the `AmazonEC2ContainerRegistryFullAccess` permission policy to it.
2. Create a private Amazon ECR repository with name `vhive-bench`.