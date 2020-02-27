## Definition

As mentioned in the [documentation](https://www.testcontainers.org/), Testcontainers is a Java library that supports JUnits tests, providing lightweight and throwaway instances of anything that can run in a Docker container. It make some kinds of tests easier, such data access layer integration tests and application integration tests, with no need of complex setup.

## Prerequisites

The prerequisites to use Testcontainers are [install Docker](https://docs.docker.com/install/) and a suppurted JVM testing framework, such JUnit 4, Jupiter/JUnit 5, Spock or a manual code to control the container.

## Usage

### Dependencie

Testcontainers is distributed in a main functionality JAR and in a specialized module JAR with a common version number and, as a library, it needs to be imported into the project.

#### Importing the core library

```
testImplementation("org.testcontainers:testcontainers:1.12.5")
```

#### Importing specialized modules

- JUnit 5 and Postgres

```
testImplementation("org.testcontainers:postgresql:1.12.5")      
testImplementation("org.testcontainers:junit-jupiter:1.12.5")
``` 

- Avoid specify the version of each dependency

```
implementation(plataform("org.testcontainers:testcontainers-bom:1.12.5")) // import bom
testImplementation("org.testcontainers:postgresql")
testImplementation("org.testcontainers:junit-jupiter")
```

### Create the container
