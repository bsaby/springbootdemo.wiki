## Prerequisites:
### Project:
* WAR package project: <br>
Generate by `mvn archetype:generate -DarchetypeGroupId=org.apache.maven.archetypes -DarchetypeArtifactId=maven-archetype-webapp -DarchetypeVersion=1.4`
* JAR package project:<br>
  * https://github.com/bsaby/springbootdemo
### End Game
* Add the following to pom.xml and change the id to get the latest azure-webapp-maven plugin
```
<pluginRepositories>
    <pluginRepository>
        <id>commicrosoftazure-{id}</id>
        <name>commicrosoftazure-{id}</name>
        <url>https://oss.sonatype.org/content/repositories/commicrosoftazure-{id}/</url>
    </pluginRepository>
</pluginRepositories>
```
### Regression Test 
* Install the newest code into local Maven repo - the newest code is in develop branch
* Add the following to pom.xml and change id to the latest staging bit id
```
 <pluginRepositories>
     <pluginRepository>
         <id>{id}</id>
         <name>{id}</name>
         <url>https://oss.sonatype.org/content/repositories/{id}/</url>
     </pluginRepository>
 </pluginRepositories>
```
## Auth with Azure
* Can auth with Azure CLI logged with Service Principal
* Can auth with Azure CLI logged interactively
> Note: [How to create-a-service-principal](https://docs.microsoft.com/en-us/cli/azure/create-an-azure-service-principal-azure-cli?view=azure-cli-latest#create-a-service-principal)

## azure-webapp:config
### Can generate v2 configuration
* Can generate configuration by
`mvn com.microsoft.azure:azure-webapp-maven-plugin:{test-version}:config`
* Can deploy after generating configuration
### Can update v2 configuration 
* Can update Application setting
  * appName
  * resourceGroup
  * region
  * pricingTier
* Can update Runtime setting
  * os
  * javaVersion
  * webContainer
  * image
  * serverId
  * registryUrl
* Can update DeploymentSlot setting
  * name
  * configurationSource
* Can show a warning if config v1 configuration
* Can show warning if there are errors in the configuration
* Verify default value will be the old value of the same attribute
* Verify it should not update node which is not modified (Some attribute values ${property}, the attribute should not be modified if the value is not changed)
* Can deploy after updating configuration