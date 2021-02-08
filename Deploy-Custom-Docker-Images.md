WIP 

***
Orbit Commands 

`orbit build `

`orbit list `

`orbit delete `

`orbit run`


***




***

Docker Image build command

export ENV_NAME=dev-env
export CUSTOM_IMAGE_NAME=custom_image1
export DOCKER_FILE_PATH=../images/my-custom-docker-image/
export TEAM_NAME=lake-user

`orbit build image --debug -e $ENV_NAME -d $DOCKER_FILE_PATH -n $CUSTOM_IMAGE_NAME`

--
Build Orbit profile for using Docker Image


`orbit build profile --debug --env $ENV_NAME --team $TEAM_NAME -`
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
