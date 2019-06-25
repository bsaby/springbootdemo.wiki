## azure-webapp:deploy
> Note: For v2 sample usages can be found [here](https://github.com/Microsoft/azure-maven-plugins/blob/master/docs/web-app-samples.md).
### For V2 Web App:
* Can deploy to Web App on Windows
* Can deploy to Web App on Linux
* Can deploy to Web App for Containers with public DockerHub container image
* Can deploy to Web App for Containers with private DockerHub container image
* Can deploy to Web App for Containers with private container registry
* Can create both java8 and java11 Web App if it does not exist
* After java11 web app creation, Verify the stack belongs to java11 in Azure Portal
* Can get a warning message if users mix-deploy the war artifact with other kinds of artifacts 
* Just do the deploy if specify an existing web app and skip the `runtime` configuration
* Can deploy Web App to existing App Service Plan
* Can update app service plan for existing app service
* Can update Web App application settings
* Can access web app URL
### For V2 deployment slot: 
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
### For V1 Web App:
* Can deploy to Web App on Windows
* Can deploy to Web App on Linux
* Can deploy to Web App for Containers with public DockerHub container image
* Can deploy to Web App for Containers with private DockerHub container image
* Can deploy to Web App for Containers with private container registry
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







[Click here to see detail v1 configuration information](https://github.com/microsoft/azure-maven-plugins/blob/master/azure-webapp-maven-plugin/v1-schema.md)
### Can deploy in the [Azure Cloud Shell](https://docs.microsoft.com/en-us/azure/cloud-shell/overview)
* Generate an empty webapp project through the following command in the Cloud Shell<br>
`mvn archetype:generate -DarchetypeGroupId=org.apache.maven.archetypes -DarchetypeArtifactId=maven-archetype-webapp -DarchetypeVersion=1.4`
* Add the corresponding [PluginRepositories](https://github.com/Microsoft/azure-maven-plugins/wiki/Test-Plan-for-Web-App#prerequisites) information to the pom.xml
* Generate configurations by `mvn com.microsoft.azure:azure-webapp-maven-plugin:{test-version}:config`
* Test as an normal webapp project