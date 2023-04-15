Build Docker Images
* in folder with Dockerfile: `docker build -t tpups/wfbc-page-api .`

Tagging with registry (Docker Hub) username is necessary to push to registry:
> docker tag wfbc-page-webapp tpups/wfbc-page-webapp

> docker tag wfbc-page-api tpups/wfbc-page-api

To run a Docker container named webapp:
> docker run -p 5000:80 -e BLAZOR_ENVIRONMENT=Development --name webapp wfbc-page-webbapp     
  
To run a Docker container named webapi:
> docker run --rm -it -p 5010:80 -e ASPNETCORE_ENVIRONMENT=Development --name webapi wfbc-page-api