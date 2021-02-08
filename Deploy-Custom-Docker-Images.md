WIP 

***
Orbit Commands 

# orbit init --help

Usage: orbit init [OPTIONS]

  Creates an Orbit Workbench manifest model file (yaml) where all your deployment settings will rest.

Options:

  -n, --name TEXT                 The name of the Orbit Workbench environment. MUST be unique per AWS account.  [default: my-env]

  -r, --region TEXT               AWS Region name (e.g. us-east-1). If None, it will be inferred.

  --foundation / --no-foundation  Create Orbit foundation default manifest. [default: True]

  --debug / --no-debug            Enable detailed logging.  [default: False]
  --help                          Show this message and exit.


# orbit build --help

Usage: orbit build [OPTIONS] COMMAND [ARGS]...

  Build images,profiles,etc in your Orbit Workbench.

Options:
  --help  Show this message and exit.

Commands:
  image    Build and Deploy a new Docker image into ECR.
  profile  Build and Deploy a new Docker image into ECR.



## orbit build image --help

Usage: orbit build image [OPTIONS]

  Build and Deploy a new Docker image into ECR.

Options:
  -e, --env TEXT        Orbit Environment.  [required]
  -d, --dir TEXT        Dockerfile directory.  [required]
  -n, --name TEXT       Image name.  [required]
  -s, --script TEXT     Build script to run before the image build.
  -r, --region TEXT     AWS Region name (e.g. us-east-1). If None, it will be
                        infered.

  --debug / --no-debug  Enable detailed logging.  [default: False]
  --help                Show this message and exit.

Example

`orbit build image --debug -e dev-env -d ../images/my-custom-docker-image/ -n custom_image1`

--

## orbit build profile --help

Usage: orbit build profile [OPTIONS] PROFILE

  Build and Deploy a new Docker image into ECR.

Options:
  -e, --env TEXT        Orbit Environment.  [required]
  -t, --team TEXT       Orbit Team.  [required]
  --debug / --no-debug  Enable detailed logging.  [default: False]
  --help                Show this message and exit.

`orbit build profile --debug --env dev-env --team lake-user -`
`{`
        `"display_name": "Custom Image",`
        `"slug": "nano",`
        `"description": "2 CPU + 2G MEM",`
        `"kubespawner_override": {`
        	`"image": "<account#>.dkr.ecr.<ecr_region>.amazonaws.com/<custom_image1",`
            `"cpu_guarantee": 2,`
            `"cpu_limit": 2,`
            `"mem_guarantee": "1G",`
            `"mem_limit": "1G"`
        `}`
`}`

***

# orbit list --help

Usage: orbit list [OPTIONS] COMMAND [ARGS]...

  List images,profiles,etc in your Orbit Workbench.

Options:
  --help  Show this message and exit.

Commands:

  env      List all Docker images available into the target environment.

  image    List all Docker images available into the target environment.

  profile  Build and Deploy a new Docker image into ECR.


## orbit list env --help 
Usage: orbit list env [OPTIONS]

  List all Docker images available into the target environment.

Options:
  --debug / --no-debug  Enable detailed logging.  [default: False]
  --help                Show this message and exit.

## orbit list image --help

Usage: orbit list image [OPTIONS]

  List all Docker images available into the target environment.

Options:
  -e, --env TEXT        Orbit Environment.  [required]
  -r, --region TEXT     AWS Region name (e.g. us-east-1). If None, it will be
                        infered.

  --debug / --no-debug  Enable detailed logging.  [default: False]
  --help                Show this message and exit.

Example 
`orbit list image -env dev_env `

## orbit list profile --help

Usage: orbit list profile [OPTIONS]

  Build and Deploy a new Docker image into ECR.

Options:
  -e, --env TEXT        Orbit Environment.  [required]
  -t, --team TEXT       Orbit Team.  [required]
  --debug / --no-debug  Enable detailed logging.  [default: False]
  --help                Show this message and exit.

***


# orbit delete --help

Usage: orbit delete [OPTIONS] COMMAND [ARGS]...

  Delete images,profiles,etc in your Orbit Workbench.

Options:
  --help  Show this message and exit.

Commands:

  image    Destroy a Docker image from ECR.

  profile  Build and Deploy a new Docker image into ECR.

## orbit delete image --help

Usage: orbit delete image [OPTIONS]

  Destroy a Docker image from ECR.

Options:
  -e, --env TEXT        Orbit Environment.  [required]
  -n, --name TEXT       Image name.  [required]
  --debug / --no-debug  Enable detailed logging.  [default: False]
  --help                Show this message and exit.


## orbit delete profile --help

Usage: orbit delete profile [OPTIONS]

  Build and Deploy a new Docker image into ECR.

Options:
  -e, --env TEXT        Orbit Environment.  [required]
  -t, --team TEXT       Orbit Team.  [required]
  -p, --profile TEXT    Profile name to delete  [required]
  --debug / --no-debug  Enable detailed logging.  [default: False]
  --help                Show this message and exit.

***

# orbit run --help

Usage: orbit run [OPTIONS] COMMAND [ARGS]...

  Execute containers in the Orbit environment

Options:
  --help  Show this message and exit.

Commands:

  notebook  Run notebook in a container

  python    Run python script in a container

## orbit run notebook --help 
Usage: orbit run notebook [OPTIONS] INPUT

  Run notebook in a container

Options:
  -e, --env TEXT                Orbit Environment to execute container in.
                                [required]

  -t, --team TEXT               Orbit Team Space to execute container in.
                                [required]

  -u, --user TEXT               Jupyter user to execute container as.
                                [default: jovyan]

  --wait / --no-wait            Wait for execution to complete.  [default:
                                False]

  --delay INTEGER               If --wait, this is the number of seconds to
                                sleep between container state checks.

  --max-attempts INTEGER        If --wait, this is the number of times to
                                check container state before failing.

  --tail-logs / --no-tail-logs  If --wait, print a tail of container logs
                                after execution completes.  [default: False]

  --debug / --no-debug          Enable detailed logging.  [default: False]
  --help                        Show this message and exit.


## orbit run python --help

Usage: orbit run python [OPTIONS] INPUT

  Run python script in a container

Options:
  -e, --env TEXT                Orbit Environment to execute container in.
                                [required]

  -t, --team TEXT               Orbit Team Space to execute container in.
                                [required]

  -u, --user TEXT               Jupyter user to execute container as.
                                [default: jovyan]

  --wait / --no-wait            Wait for execution to complete.  [default:
                                False]

  --delay INTEGER               If --wait, this is the number of seconds to
                                sleep between container state checks.

  --max-attempts INTEGER        If --wait, this is the number of times to
                                check container state before failing.

  --tail-logs / --no-tail-logs  If --wait, print a tail of container logs
                                after execution completes.  [default: False]

  --debug / --no-debug          Enable detailed logging.  [default: False]
  --help                        Show this message and exit.


***

