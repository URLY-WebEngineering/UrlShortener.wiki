In this wiki we are going to describe the methodology followed by the group to work on this project and other relevant things.

# Methodology
We are following the [Agile Model Driven Development](http://www.agilemodeling.com/essays/amdd.htm)

\#TODO: explain AMDD

In the project repository, we use the Feature Branch and Merge Request Git workflow, where a new branch is created for every new feature being added to the project and when the feature is implemented, a Github Pull Request is created to merge the feature branch to the master branch.

# Repository Settings
To ensure that all developers follow the previous workflow and every new feature is implemented in a new branch, the master branch was protected:  
`Project Repository -> Settings -> Branches -> Branches protection rules -> Add`
The rule added forces the pull request to be reviewed by another developer, the status checks to pass and restrict the branch so nobody can push to the main branch.

# Continuous Integration
We use [travis-ci.com](https://travis-ci.com/) as the tool for CI (Continuous Integration).
We have added the plugin to [sonarcloud](https://sonarcloud.io/) for Code Analysis and Test Coverage.

\#TODO: explain how it has been added (test, jacoco, sonarqube, travis/sonarcloud)

In addition, to ensure a consistent code style across all the project, we have decided to use the [Google Java Format](https://github.com/google/google-java-format) using the following Gradle Plugin: [sherter/google-java-format-gradle-plugin](https://github.com/sherter/google-java-format-gradle-plugin)

# API Documentation
For documenting the API of the backend, we will follow the [Open API](https://swagger.io/specification/) using the [Springdoc](https://springdoc.org/) library.

Every controller MUST be documented with at least the following information:
- `@Operation(summary = "...")` and the description must start with a verb in 3rd person (e.g. Redirects the shortened URL identified by id to the original URL).
- `@ApiResponses(value = {@ApiResponse(responseCode = "XXX", description = "...", content = @Content(...)), ...})`.

For more information, see:
- [Baeldung: Documenting a Spring REST API: Using OpenAPI3.0](https://www.baeldung.com/spring-rest-openapi-documentation)
- [Springdoc: Other Resources](https://springdoc.org/#other-resources)
- For inspiration about how to describe a controller, see https://dev.bitly.com/api-reference