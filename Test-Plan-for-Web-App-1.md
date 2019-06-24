## Prerequisites:
### End Game
* Prepare a web app maven project by command: <br>
`mvn archetype:generate -DarchetypeGroupId=org.apache.maven.archetypes -DarchetypeArtifactId=maven-archetype-webapp -DarchetypeVersion=1.4`
* Add the following to pom.xml to get the latest azure-webapp-maven plugin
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
* Prepare a web app maven project by command: <br>
`mvn archetype:generate -DarchetypeGroupId=org.apache.maven.archetypes -DarchetypeArtifactId=maven-archetype-webapp -DarchetypeVersion=1.4`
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
## azure-webapp:config
### Can generate configuration for v2 configuration
* Can generate configuration with the following command:<br>
`mvn com.microsoft.azure:azure-webapp-maven-plugin:{test-version}:config`
* Could deploy after generating configuration
### Can update configuration for v2 configuration
* Can update Application Setting
  * appName
  * resourcegroup
  * region
  * pricingTier
* Can update Runtime Setting 
  * os
  * javaVersion
  * webContainer
  * runtimeStack
* Can update DeploymentSlot Setting 
  * name
  * ConfigurationSource
* Default value will be the old value of the same attribute
* It should not update node which is not modified (Some attribute values ${property}, the attribute should not be modified if the value is not changed)
* Could deploy after updating configuration
## azure-webapp:deploy