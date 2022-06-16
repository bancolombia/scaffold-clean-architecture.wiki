# Introduction

Like you can research by using the project, it generates a multi-module gradle project, each module represents a subproject that has some considerations:

- applications:
  - app-service: Main bootable application with setup configurations.
- domain:
  - model: Domain models for the application, it also has the ports definitions.
  - use-case: Domain business logic for the application processes.
- infrastructure:
  - entry-points: Some modules which exposes the use-cases capabilities through an API of any protocol
  - driven-adapter: Some modules that implements the ports defined in the domain model. Could be for example an access to a database.
  - helpers: Some modules that helps the adapters, could be for example a transformation module.
- other non gradle modules: Could be test projects, pipelines, etc...

# Templating

All our modules are generated based on templating using mustache, this templates are located in the resources directory of the project.
Actually this templates should consider some variables that will impact the template, this variables are:
- lombok: Boolean variable enabled by default, that implies that if you will use any lombok annotation you should consider implement the vanilla version when lombok is disabled.
- metrics: Boolean variable enabled by default, that implies that you should implement some metric generator only when enabled.
- language: (java|kotlin) you should use this value if you need to determine when run a custom configuration depending on the language.
- reactive: Boolean variable disabled by default, this variable should be used to determine the resources directory of the templates by following the standard \<module-name> for non reactive and \<module-name>-reactive for reactive modules.

## Predefined variables
- **projectName**: the project name assigned by the user when running the `cleanArchitecture` task.
- **projectNameLower**: the same value of projectName but in lower case.
- **package**: package defined by the user when the project was created, for example**: `co.com.bancolombia.sample`
- **packagePath**: package path of the package defined, for example: `co/com/bancolombia/sample`
- **language**: language of the project, could be `java` or `kotlin`
- versions defined in `Constants`
    - **pluginVersion**: `Constants.PLUGIN_VERSION`
    - **springBootVersion**: `Constants.SPRING_BOOT_VERSION`
    - **kotlinVersion**: `Constants.KOTLIN_VERSION`
    - **sonarVersion**: `Constants.SONAR_VERSION`
    - **jacocoVersion**: `Constants.JACOCO_VERSION`
    - **gradleVersion**: `Constants.GRADLE_WRAPPER_VERSION`
    - **asyncCommonsStarterVersion**: `Constants.RCOMMONS_ASYNC_COMMONS_STARTER_VERSION`
    - **objectMapperVersion**: `Constants.RCOMMONS_OBJECT_MAPPER_VERSION`
    - **coberturaVersion**: `Constants.COBERTURA_VERSION`
    - **lombokVersion**: `Constants.LOMBOK_VERSION`
    - **commonsJmsVersion**: `Constants.COMMONS_JMS_VERSION`

# Implementing a new module

When you will implement a new module related to infrastructure layer you should keep in mind the required modifications.

1. Add the resource templates in the correct location depending of your module type and the project type (reactive or not reactive).

    |module type|resources path|
    |----|---------------|
    |Driven Adapter|resources/driven-adapter/\<module-name>(-reactive)|
    |Entry Point|resources/entry-point/\<module-name>(-reactive)|
    |Helper|resources/helper/\<module-name>(-reactive)|
    |Pipeline|resources/pipeline/\<module-name>|
    |Test|resources/test/\<module-name>|

2. Implement the ModuleFactory for the new module type in the correct package.

    |module type|package|
    |----|---------------|
    |Driven Adapter|co.com.bancolombia.factory.adapters|
    |Entry Point|co.com.bancolombia.factory.entrypoints|
    |Helper|co.com.bancolombia.factory.helpers|
    |Pipeline|co.com.bancolombia.factory.pipelines|
    |Test|co.com.bancolombia.factory.tests|

    When you implement a new `ModuleFactory` which definition is:
    ```java
    public interface ModuleFactory {
    void buildModule(ModuleBuilder builder) throws IOException, CleanException;
    }
    ```

    You will receive a `ModuleBuilder` instance which has a lot of utilities to achieve the module generation by doing operation on the project files.

    Some common operations are:

    - setupFromTemplate
    ```java
    public void setupFromTemplate(String resourceGroup) throws IOException, ParamNotFoundException {}
    ```
    This will load the template definition from the resource directory, this definition should be a json file called `definition.json`   which has the structure:
    ```json
    {
        "folders": [
        "infrastructure/driven-adapters/dynamo-db/src/test/{{language}}/{{packagePath}}/dynamodb/helper"
        ],
        "files": {},
        "java": {
        "driven-adapter/dynamo-db/build.gradle.mustache": "infrastructure/driven-adapters/dynamo-db/build.gradle"
        },
        "kotlin": {
        "driven-adapter/dynamo-db/build.gradle.kts.mustache": "infrastructure/driven-adapters/dynamo-db/build.gradle.kts"
        }
    }
    ```
    Where:
        - folders: new directiries to be created, usually are empty test directories.
        - files: file map to be created for both languages `java` and `kotlin`.
        - java: file map to be created only for java projects.
        - kotlin: file map to be created only for kotlin projects.
    
    file map refers to, in the above example for java exists the key: `driven-adapter/dynamo-db/build.gradle.mustache` and the value `infrastructure/driven-adapters/dynamo-db/build.gradle`, it means that the file with that key will be generated in the value path. for paths value you could use variables for example `infrastructure/driven-adapters/dynamo-db/src/main/{{language}}/{{packagePath}}/dynamodb/config/DynamoDBConfig.java`

    - appendToSettings
    ```java
    public void appendToSettings(String module, String baseDir) throws IOException {}
    ```

    This method will add a new module to the `setting.gradle` file, you should pass the module name and the module location.

    - appendDependencyToModule
    ```java
    public void appendDependencyToModule(String module, String dependency) throws IOException {}
    ```

    This method adds a new dependency for the indicated module, you could use the method `buildImplementationFromProject` located in Utils class to create the dependency definition depending on the language. for example:
    ```java
        String dependency = Utils.buildImplementationFromProject(builder.isKotlin(), ":dynamodb");
        builder.appendDependencyToModule(APP_SERVICE, dependency);
    ```

    - appendToProperties
    ```java
    public ObjectNode appendToProperties(String path) throws IOException {}
    ```

    This method gets or creates a new ObjectNode of the application.yaml file, and you can add the custom properties to this file. For example:
    The next code adds the property `spring.datasource.url=jdbc:h2:mem:test` and the property `spring.datasource.driverClassName=org.h2.Driver`
    ```java
        builder
            .appendToProperties("spring.datasource")
            .put("url", "jdbc:h2:mem:test")
            .put("driverClassName", "org.h2.Driver");
    ```

3. Add the type of module in the correct enum.

    |module type|enum|
    |----|---------------|
    |Driven Adapter|co.com.bancolombia.factory.adapters.ModuleFactoryDrivenAdapter.DrivenAdapterType|
    |Entry Point|co.com.bancolombia.factory.entrypoints.ModuleFactory.EntryPoint|
    |Helper|co.com.bancolombia.factory.helpers.ModuleFactoryHelpers.EntryPointType|
    |Pipeline|co.com.bancolombia.factory.pipelines.ModuleFactoryPipeline.PipelineType|
    |Test|co.com.bancolombia.factory.tests.ModuleFactoryTests|

4. Add the instantiation block in the correct class according to the new type.

    |module type|factory class|
    |----|---------------|
    |Driven Adapter|co.com.bancolombia.factory.adapters.ModuleFactoryDrivenAdapter|
    |Entry Point|co.com.bancolombia.factory.entrypoints.ModuleFactory|
    |Helper|co.com.bancolombia.factory.helpers.ModuleFactoryHelpers|
    |Pipeline|co.com.bancolombia.factory.pipelines.ModuleFactoryPipeline|
    |Test|co.com.bancolombia.factory.tests.ModuleFactoryTests|

5. Add new required parameters in the task (Optional if required)

    For example the `generic` type of the driven adapter task requires a `name` argument, so in the task there is the option:
    ```java
    @Option(option = "name", description = "Set driven adapter name when GENERIC type")
    public void setName(String name) {
        this.name = name;
    }
    ```

    And then adds the value to the params
    ```java
    builder.addParam("task-param-name", name);
    ```

    The use the param in code or template
    In code:
    ```java
    builder.getParam("task-param-name")
    ```

# Modifying a module

    You should keep in mind the above documentation for creating a new module, and basically modify the necessary templates and the corresponding module factory.

# Testing in local
   1. Make the changes which you want to try.
   2. Change the version of the plugin for your custom own version in the `gradle.properties` file, for example: systemProp.version=2.4.1.1
   3. Publish the plugin to mavenLocal by running:
   ```shell
   gradle publishToMavenLocal
   ```
   1. Generates a new clean architecture project using the local project.

   To achieve it you have two options:

   - Using build.gradle.

        Create a build.gradle file in an empty folder with the next content:

        ```gradle
        buildscript {
            repositories {
            mavenLocal()
            }
            dependencies {
            classpath "co.com.bancolombia.cleanArchitecture:scaffold-clean-architecture:2.4.1.1"
            }
        }

        apply plugin: "co.com.bancolombia.cleanArchitecture"
        ```

        Then run the respective `gradle ca` task with your custom arguments.
        **You should modify again the `build.gradle` to use the above syntax**

   - Using `settings.gradle`

        Create a build.gradle file in an empty folder with the next content:

        ```gradle
        plugins {
            id "co.com.bancolombia.cleanArchitecture" version "2.4.1.1"
        }
        ```
        Create a settings.gradle file in an empty folder with the next content:

        ```gradle
        pluginManagement {
            repositories {
                mavenLocal()
                gradlePluginPortal()
            }
        }
        ```

        Then run the respective `gradle ca` task with your custom arguments.
        **You should modify again the `settings.gradle` adding the content on the beginning of the file**

    Then you can use the other tasks related to the plugin.



