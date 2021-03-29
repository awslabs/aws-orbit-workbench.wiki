## Attach the policy your admin created to your IAM role/user

Checkout the last step in [Admin Guide](https://github.com/awslabs/aws-orbit-workbench/wiki/Configure-User-Local-Access) 

## Sync your file with _kubectl_ or _devspace_

There are two methods you can use to sync your work:

### `kubectl cp`

`kubectl cp` gives you the ability to copy your work to your orbit workspace. 

```
kubectl cp <src> <orbit team>/<your container>:<destination path>
```

For example:

```
export DIR = …
kubectl cp $DIR lake-user/jupyter-amirbo:/home/jovyan/private/ --no-preserve=true
```

To get your container:

* Open up your orbit notebook

* ```echo $HOSTNAME```

### ```devspace```

```devspace``` allows you to continuously sync your local and orbit workspace

To install ```devspace```:

https://devspace.cloud/docs/cli/getting-started/installation

To sync:

```
devspace sync --container-path <container path> --local-path <local path> --namespace <your team> --pod <your container>
```

For example:

```
devspace sync --container-path /home/jovyan/private/python-utils --local-path python-utils --namespace lake-creator --pod jupyter-amirbo
```

