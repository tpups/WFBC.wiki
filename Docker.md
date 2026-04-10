### GitHub Container Registry
`docker build -t ghcr.io/tpups/wfbc-page-api:latest .`

`docker push ghcr.io/tpups/wfbc-page-api:latest`

### Docker Hub (OLD):
Docker Hub disabled automated builds for free accounts, so need to build Docker images locally, then push to Docker Hub:
* in folder with Dockerfile: `docker build -t tpups/wfbc-page-api:latest .`
* Apple silicon: `docker buildx build --platform linux/amd64 -t tpups/wfbc-page-api:latest .`
* tag with `latest` for master branch and `dev-latest` for dev branch.
* Easy to push to Hub from Docker Desktop.
* Pull down latest image from server and restart container (see Hosting section).
* TODO: look into hosting Docker build server on TrueNAS box.

To run a Docker container named webapp:
* `docker run -p 5000:80 -e BLAZOR_ENVIRONMENT=Development --name webapp wfbc-page-webbapp`
  
To run a Docker container named webapi:
* `docker run --rm -it -p 5010:80 -e ASPNETCORE_ENVIRONMENT=Development --name webapi wfbc-page-api`

Dockerfile needs updating when .NET version is updated.