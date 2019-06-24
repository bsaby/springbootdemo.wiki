## azure-webapp:deploy
### For V1:
#### Can deploy to Web App on Windows
* Create a Web App if it does not exist
* Can update application settings
* for war package
   * Can deploy through ftp deployment type
   * Can deploy through war deployment type
       * Can deploy to ROOT
       * Can deploy to other context paths
       * Can specify the war file location
* for jar
  * Can deploy through jar deployment type
  * Can deploy through zip deployment type
* Can access Web App URL









### Can deploy in the [Azure Cloud Shell](https://docs.microsoft.com/en-us/azure/cloud-shell/overview)
* Generate an empty webapp project through the following command in the Cloud Shell<br>
`mvn archetype:generate -DarchetypeGroupId=org.apache.maven.archetypes -DarchetypeArtifactId=maven-archetype-webapp -DarchetypeVersion=1.4`
* Add the corresponding [PluginRepositories](https://github.com/Microsoft/azure-maven-plugins/wiki/Test-Plan-for-Web-App#prerequisites) information to the pom.xml
* Generate configurations by `mvn com.microsoft.azure:azure-webapp-maven-plugin:{test-version}:config`
* Test as an normal webapp project