## Install kubectl

```
sudo curl -k -sS -O https://amazon-eks.s3.us-west-2.amazonaws.com/1.19.6/2021-01-05/bin/linux/amd64/kubectl
sudo mv kubectl /usr/local/bin
sudo chmod 755 /usr/local/bin/kubectl
```

## Point your local kubectl to the cluster

```
aws eks update-kubeconfig --name orbit-dev-env --role-arn arn:aws:iam::`aws sts get-caller-identity --query Account --output text`:role/orbit-dev-env-admin --region <YOUR CLUSTER REGION>
```

## Grant orbit AssumeRole to your IAM role/user

1. Go to your IAM console -> Roles

2. Search for orbit-dev-env-admin

3. Trust relationships -> Edit trust relationship

4. Add your IAM role/user to the trust relationship. Example:

   ```json
   {
         "Effect": "Allow",
         "Principal": {
           "AWS": <YOUR ARN>
         },
         "Action": "sts:AssumeRole"
   },
   ```

5. Update Trust Policy

## Test kubectl functionality

Run ``` kubectl get pods ```. If everything went well, you should be able to see pods running in orbit namespace

## Add IAM user/role to the cluster

1. Edit the ConfigMap by:

   ``` kubectl edit -n kube-system configmap/aws-auth ```

2. 

## Create a role policy for the users

Sample policy:

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": "eks:DescribeCluster",
            "Resource": "*"
        },
        {
            "Sid": "VisualEditor1",
            "Effect": "Allow",
            "Action": "sts:AssumeRole",
            "Resource": "<ARN OF YOUR ROLE>"
        }
    ]
}
```

