# Docker-compose bundle

To host and configure all microservices, we are using Kubernetes in production and docker-compose in development. Docker-compose enables easier configuration and maintenance for local development and e2e testing. The docker-compose bundle is generated in the [jore4-flux](https://github.com/HSLdevcom/jore4-flux) repository and the built bundle is hosted in the [jore4-tools](https://github.com/HSLdevcom/jore4-tools) repository.

Below, you can see the flows of how the docker-compose bundle is created and how it is used.

## (Auto-)update docker bundle

The docker bundle is generated based on the `common.yaml` and `e2e.yaml` value files using gomplate.
- To update some environment variables or docker image versions, just do the changes accordingly in these value files.
- Call the `./development.sh generate` script to generate the docker-compose.yml and external secret files.
- Commit the changes to the jore4-flux repository, the CI automation will create a tar.gz file and store it at the jore4-tools repository as a release.

Note: there's a githuw workflow in the jore4-flux repository that checks for docker image changes in Docker Hub once an hour. If there are any new image versions, it will automatically update the `common.yaml` values file, generate a new bundle and create a pull request with these changes.

![Auto-update docker bundle](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/HSLdevcom/jore4/main/wiki/images/docker-bundle-update-flow.puml)

## Docker bundle in e2e tests

When a microservice (e.g. jore4-ui) has changes and a pull request is created, the following github workflow is executed:
- A new version of the jore4-ui docker image gets built and pushed to Docker Hub.
- The workflow downloads the latest stable version of the docker bundle from the jore4-tools repository.
- The docker bundle gets patched and the newly created version of the jore4-ui image is used in place of the version set in the docker bundle.
- We run the e2e tests in this patched setup, thus verify that the new jore4-ui version is compatible with the rest of the microservices.

![Docker bundle in e2e tests](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/HSLdevcom/jore4/main/wiki/images/docker-bundle-e2e-flow.puml)

## Docker bundle in local development

The docker bundle is also a good solution if you wish to reuse the existing docker images for dependencies when you are developing your own microservice. See the [jore4-tools](https://github.com/HSLdevcom/jore4-tools#download-docker-bundlesh) repository on how to download the bundle and pin microservice versions on demand.

![Docker bundle in local development](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/HSLdevcom/jore4/main/wiki/images/docker-bundle-local-development-flow.puml)

## Autoupdate HTTPS certificate

![Autoupdate HTTPS certificate](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/HSLdevcom/jore4/main/wiki/images/azure-certificate-update-flow.puml)

asc -> kv : "star-jore-hsl-fi-certificate" App Service Certificate is automatically renewed by Azure and pushed to hsl-jore4-common-vault as secret "star-jore-hsl-fi-certificate". In case it already exists, it gets updated.
kv -> appgw : when appgw is created, the play-configure-certificate playbook is used to create a "hsl-jore4-[env]-cert" certificate within application gateway. It points to the key-vault secret "star-jore-hsl-fi-certificate", so when it is updated, the appgw certificate is also updated automatically.
ingress -> appgw : ingress tells the appgw that which certificate is to be used for the given hostname.