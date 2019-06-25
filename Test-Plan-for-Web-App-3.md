> Note: For detailed v1 configuration can be found [here](https://github.com/microsoft/azure-maven-plugins/blob/master/azure-webapp-maven-plugin/v1-schema.md).
### For V1 Web App:
* Can create both java8 and java11 Web App if it does not exist
* Can deploy to Web App on Windows
* Can deploy to Web App on Linux
* Can deploy to Web App for Containers with public DockerHub container image
* Can deploy to Web App for Containers with private DockerHub container image
* Can deploy to Web App for Containers with private container registry
* Can deploy through `zip` deployment type
* Can deploy through `auto` or empty deployment type
  * use `war` deployment if the `<packaging>` is set to war 
    * Can deploy to ROOT
    * Can deploy to other context paths
    * Can specify the war file location
  * use `jar` deployment if the `<packaging>` is set to jar 
  * Otherwise, the plugin will skip the deployment
* Can deploy Web App to existing App Service Plan
* Can update app service plan for existing app service
* Can update Web App application settings
* Can access web app URL

### For V1 deployment slot:
* Can deploy to Deployment Slot on Windows
* Can deploy to Deployment Slot on Linux
* Can deploy to Deployment Slot for Containers with public DockerHub container image
* Can deploy to Deployment Slot for Containers with private DockerHub container image
* Can deploy to Deployment Slot for Containers with private container registry
* Can create a new Deployment Slot without any configuration when configurationSource set to `new`
* Can create a new Deployment Slot and copy parent web app configuration when configurationSource set to `parent`
* Can create a new Deployment Slot and copy the configuration from another slot when configurationSource set to `another slot name`
* Can create new Deployment Slot and copy parent web app configuration when `configurationSource` is not specified
* Can report error if configurationSource set to a non-existing slot name
* Can report an error if the web app doesn't exist
* Can update Web App application settings
* Can access deployment slot URL