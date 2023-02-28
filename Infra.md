# Docker-compose bundle

To host and configure all microservices, we are using Kubernetes in production and docker-compose in development. Docker-compose enables easier configuration and maintenance for local development and e2e testing. The docker-compose bundle is generated in the [jore4-flux](https://github.com/HSLdevcom/jore4-flux) repository and the built bundle is hosted in the [jore4-tools](https://github.com/HSLdevcom/jore4-tools) repository.

Below, you can see the flows of how the docker-compose bundle is created and how it is used.

## Auto-update docker bundle

![Auto-update docker bundle](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/HSLdevcom/jore4/main/wiki/images/docker-bundle-update-flow.puml)

## Docker bundle in e2e tests

![Docker bundle in e2e tests](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/HSLdevcom/jore4/main/wiki/images/docker-bundle-e2e-flow.puml)

## Docker bundle in local development

![Docker bundle in local development](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/HSLdevcom/jore4/main/wiki/images/docker-bundle-local-development-flow.puml)