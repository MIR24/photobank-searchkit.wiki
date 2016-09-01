Use dev-photobank branch for self-hosted photobank.  
Use external-client-dev as built-in client for your application.  
Build production build with docker:  
```
docker run  -it --rm --name build -v "$PWD":/usr/src/app -w /usr/src/app barantaran/docker-node-4-8080:latest /bin/bash build.sh
```

You can rebuild docker image by yourself using [Dockerfile](https://github.com/photobank/docker-node-4).