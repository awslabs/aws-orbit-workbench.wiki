### Deploying foundation (optional)

Deploying foundation is required only if your AWS account does not have the prerequisites required
for creating the Orbit environment as listed below. Our foundation deployment can deploy required resources
such as VPC, S3 Bucket and more to allow quick experimentation with Orbit.  However, it is not recommended 
for production accounts, where more AWS Well-Architected controls should be deployed per your company needs.

#### Prerequisites 

1. Orbit CLI tool is installed   
`$ pip install orbit`
2. Access to an AWS account with a role that has at least these permissions
> Note: Write a CFN/CDK to build out toolkit level resource's permissions

### Deploying new environment 
#### Prerequisites 

1. VPC with public as well as private\isolated subnets
2. An S3 bucket for scratch data used by the various teams
3. An EFS filesystem that will be access by all teams. Each team has dedicated isolated folder.
4. TBD

#### Deploying the environment 

After defining a deployment manifest (see [Example Manifest](example_manifest.yaml)), run the following command: 
This command deploys your environment that includes the EKS cluster and all other shared resources required for 
your teams to operate.

``orbit deploy env -f manifest.yaml``

It can take about 1-2 hours to deploy your environment which can vary base on your node pools definitions.

### Deploying new teams
#### Prerequisites 

1. An Existing Orbit Environment
2. Cloudformation file defining any additional resources or policies required by your teams.
3. List of default container profiles for each team use. (see profiles in [Example Manifest](example_manifest.yaml)))

#### Deploying teams

At any time, you can update your environment manifest and add new teams, or remove obsolete ones. 
The following command will create the new teams:

``orbit deploy teams -f manifest.yaml``

It can take about 10-30 min to deploy your environment which can vary base on your team configurations.


#### Destroying your environment

tbd

#### Destroying a team

tbd