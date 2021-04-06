## Deploy the demo pipeline

- Get the cloudformation for the pipeline:

`curl -LJO https://raw.githubusercontent.com/awslabs/aws-orbit-workbench/main/demo_pipeline.yaml -o demo_pipeline.yaml`

- Deploy the pipeline 

`aws cloudformation deploy --template-file demo_pipeline.yaml --stack-name orbit-demo --capabilities CAPABILITY_IAM --parameter-overrides Branch=main EnvName=demo-env Version=<orbit version> K8AdminRole=<admin role name> GitHubOAuthToken=<your oauth token>`

e.g.,
`aws cloudformation deploy --template-file demo_pipeline.yaml --stack-name orbit-demo --capabilities CAPABILITY_IAM --parameter-overrides Branch=main EnvName=demo-env Version=0.14.2 K8AdminRole=Admin GitHubOAuthToken=ghp_Vxxxxxxxxxx`


Once the cloudformation completes, the code pipeline names 'Orbit_Demo_Deploy' will start running (and the 'Orbit_Demo_Destroy' will fail and thats ok). It will take 1-2h to fully deploy the demo.

## Create a login user
### Go to the Cognito console
- Click on `Manage User Pools`
- Click on `orbit-dev-env-user-pool`
- Click on `Users and Groups` at the top of the left-hand side menu
- Click on `Create user`
  - Enter a username e.g. `orbit`
    - Make sure the `Send an invitation to this new user` is checked
    - Uncheck `Make phone number as verified`
    - Enter a valid email address
    - Make sure `Mark email as verified` is checked
      - You should get an email with a temp password within a minute
- Click on the newly created user
  - Click on the `Add to group` button
    - Add the user to `demo-lake-creator`. Click on `Add to group`
    - Add the user to `demo-lake-user`. Click on `Add to group`