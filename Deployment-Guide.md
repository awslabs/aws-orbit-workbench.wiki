### Deploying foundation (optional)

Deploying foundation is required only if your AWS account does not have the prerequisites required
for creating the Orbit environment as listed below. Our foundation deployment can deploy required resources
such as VPC, S3 Bucket, Cognito, EFS FileSystem and more to allow quick experimentation with Orbit.  However, it is not recommended 
for production accounts, where more AWS Well-Architected controls should be deployed per your company needs.

#### Prerequisites 
1. Clone the GitHub repo
   ```
   git clone https://github.com/awslabs/aws-orbit-workbench
   cd aws-orbit-workbench
   ```

2. Create and activate a Python virtual environment for the CLI 
   ```
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. Orbit CLI tool should be installed   
```
$ pip install aws-orbit
```   

4. Access to an AWS account with an IAM role that has at least the permissions to deploy the foundation and cdk tool kit resources.
> Note: Use the CFN template checked into samples

### Deploying Foundation   
```
$ orbit deploy foundation -n dev-env --no-internet-accessibility --debug
```   

### Deploying new environment 
#### Prerequisites   
> Note: If the orbit foundation is not deployed, we should make sure that the below resources exist as a part of our environment
1. VPC with public as well as private\isolated subnets (interface endpoints in case of isolated subnets).
2. An S3 bucket for scratch data used by the various teams
3. An EFS filesystem that will be access by all teams. Each team has dedicated isolated folder.
4. KMS Key
5. Cognito UserPool
6. TBD

#### Deploying the environment 

After defining a deployment manifest (see [Example Manifest](example_manifest.yaml)), run the following command: 
This command deploys your environment that includes the EKS cluster and all other shared resources required for 
your teams to operate.   
```
orbit deploy env -f ~/aws-orbit-workbench/samples/manifests/plugins/dev-env-with-plugins.yaml
```   

It can take about 1-2 hours to deploy your environment which can vary base on your node pools definitions.

### Deploying new teams
#### Prerequisites 

1. An Existing Orbit Environment
2. Cloudformation file defining any additional resources or policies required by your teams.
3. List of default container profiles for each team use. (see profiles in [Example Manifest](example_manifest.yaml)))

#### Deploying teams

At any time, you can update your environment manifest and add new teams, or remove obsolete ones. 
The following command will create the new teams:
```
orbit deploy teams -f ~/aws-orbit-workbench/samples/manifests/plugins/dev-env-with-plugins.yaml   
```

It can take about 10-30 min to deploy your environment which can vary base on your team configurations.


#### Destroying your team(s)   
```
$ orbit destroy teams --debug -e dev-env
```

#### Destroying a environment   
```
$ orbit destroy env --debug -e dev-env
```
#### Destroying a foundation   
```
$ orbit destroy foundation --debug --name dev-env
```