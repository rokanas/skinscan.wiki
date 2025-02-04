## Overview

System deployment takes place automatically via the Gitlab pipeline through jobs that are triggered by developers/maintainers via specific **commit tags**. The 3 jobs relevant to deployment are the following: 

- `build-backend`
- `build-frontend`
- `deploy`

The two `build` jobs build the docker images for the system backend and frontend and then push them to the remote repository's container registry.

Deployment to the **VPS** takes place via the `deploy` job. Since deployment involves a **docker-compose** file that pulls the system docker images from the repository's container registry, the `build` jobs must always be run first if:
- It is the very first deployment, OR
- Any aspect of the frontend or backend code has been updated / modified and that needs to be reflected in production.

## Build jobs

To trigger a build job, the **commit tag** label must include the keyword `build` in combination with either `frontend`, `backend`, or both. For example:

The following will build only the backend:
```<sh>
build-backend
```
The following will build only the frontend:
```<sh>
build-frontend
```
The following will build both backend and frontend:
```<sh>
build-backend-frontend
```
The following will build nothing:
```<sh>
build
```

## Deploy job

To trigger a deployment job, the **commit tag** label must include the keyword `deploy`, followed by a specific sequence of either `n`, `yn` or `ny`.

These suffixes serve the following purpose: running the system's **WSGI server** involves an interactive prompt that poses the following questions:
1. Do you want to download the dataset? [y/n]:
2. Do you want to delete the current data? [y/n]:

Because deployment to the **VPS** does not allow us to interact with the CLI as we do when running the server locally in **DEBUG** mode, we therefore pre-inject the values to allow everything to take place automatically. Therefore, the valid tags are the following:

Deploy without downloading the initial 10,015 image dataset:
```<sh>
deploy-n
```

Deploy and download the dataset, but do not delete currently existing image data in the database:
```<sh>
deploy-yn
```

Deploy, download the dataset and delete currently existing image data in the database:
```<sh>
deploy-yy
```

The following will deploy nothing:
```<sh>
deploy
```

## Combined jobs

The `build` and `deploy` jobs can all be triggered in a single pipeline. For example:

Build only the backend and deploy without downloading the dataset:
```<sh>
build-backend-deploy-n
```

Build both backend and frontend and deploy without downloading the dataset:
```<sh>
build-backend-frontend-deploy-n
```

Only run a deploy job without building:
```<sh>
deploy-n
```

