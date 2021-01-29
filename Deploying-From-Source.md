First an quick explanation on the how and why:

The CLI is intended to be light weight with very few dependencies. In addition, some deploy/destroy operations are long running (EKS Clusters, EKS NodeGroups, etc). Interruption of a deploy/destroy operation can leave the environment in an unstable state. To help avoid this, the operation needs to survive CLI interruptions.

The CLI first deploys a small CloudFormation stack that includes: the Orbit Admin Role, a CodeBuild Project, S3 Bucket to store artifacts, and a KMS Key to encrypt artifacts. The CLI then uses the CodeBuild Project as a remote executor, passing off and monitoring the deploy/destroy operations. If the CLI is interrupted, the CodeBuild Project will continue executing.

In order deploy the environment from source control, a CodeArtifact Repository is utilized to store the CLI and SDK packages. During deployment these libraries are installed from this repository when the CodeBuild Project initializes and when the Docker images are built. As changes are made to the CLI or SDK these packages need to by pushed to the CodeArtifact Repository before executing the destroy/deploy operation.

Scripts are provided to simplify initialization of the CodeArtifact Repository, building and pushing packages to the repository, enable login to the CodeArtifact Repository during Docker image builds. 
