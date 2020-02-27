## Definition

As mentioned in the [documentation](https://www.testcontainers.org/), Testcontainers is a Java library that supports JUnits tests, providing lightweight and throwaway instances of anything that can run in a Docker container. It make some kinds of tests easier, such data access layer integration tests and application integration tests, with no need of complex setup.

## Prerequisites

The prerequisites to use Testcontainers are [install Docker](https://docs.docker.com/install/) and a suppurted JVM testing framework, such JUnit 4, Jupiter/JUnit 5, Spock or a manual code to control the container.

## Usage

This article is based on the following code: [https://github.com/VitorPJuliani/Event](https://github.com/VitorPJuliani/Event)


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

### Create database container

There are two ways to instantiate a [database container](https://www.testcontainers.org/modules/databases/), either by creating a container object or using the JDBC URL.

#### Container object

- New container for each method

```
@Testcontainers
class JdbcEventRepositoyTest {

    @Container
    private val postgreSQLContainer = PostgreSQLContainer<Nothing>("postgres:9.6-alpine").apply {
        withDatabaseName("eventprojecttest")
        start()
    }
```

For the creation of a container, it is necessary to use the `@Container` notation on the object to be instantiate, however, it can only be used through the `@Testcontainers` notation in the class.
The second step is to instantiate the container, using a specific module, `PostgreSQLContainer<Nothing>()`, or generic, `GenericContainer<Nothing>()`. 
The recommended is pass the Docker image when using GenericContainer.
To instantiate this object, a specific Docker image can be passed or not, for example `PostgreSQLContainer<Nothing>("postgres:9.6-alpine")`. If the image is not specified, then the latest version is used.

After the instance, some methods can be applied to this object, such as defining the database name, port, user, password and the start of this container.

- Shared container between test methods

```
@Testcontainers
class JdbcEventRepositoyTest {

    companion object {
        @Container
        private val postgreSQLContainer = PostgreSQLContainer<Nothing>().apply {
            start()
        }
    }
```

For the container be shared among all test methods of the class, the container instance must be a static object. This is the only difference between instantiate a container for each method and a shared container.  

#### JDBC URL

```
spring.datasource.driver-class-name=org.testcontainers.jdbc.ContainerDatabaseDriver
spring.datasource.url=jdbc:tc:postgresql:9.6-alpine:///eventprojecttest
```

To create the JDBC URL for testcontainer, it is necessary add the driver-class-name and use `tc` into default URL. This URL provides a fresh container of the database each time that the application starts up. 

```
@SpringBootTest
class JdbcProducerRepositoryTest(@Autowired private val repository: JdbcProducerRepository) {
```

When using the URL option, the test class does not require the `@Testcontainers` and `@Container` notations, only `@SpringBootTest`, as the data source data is within the Spring application context. So, just make the dependency injection of the repository and start the tests.

[See example](https://github.com/VitorPJuliani/Event/blob/develop/src/test/kotlin/com/example/eventproject/repository/JdbcProducerRepositoryTest.kt)

### Setup 
```
fun start() {
        val dataSource = DataSourceBuilder.create()
                .url(postgreSQLContainer.jdbcUrl)
                .username(postgreSQLContainer.username)
                .password(postgreSQLContainer.password)
                .build()

        Flyway.configure().dataSource(dataSource).load().migrate()

        val jdbcTemplate = JdbcTemplate(dataSource)

        eventRepository = JdbcEventRepository(jdbcTemplate)
        producerRepository = JdbcProducerRepository(jdbcTemplate)
    }
```

After calling the `start()` method of the container, only when container is an object, we have data for creating the datasource, such as the url, name, username, password and port of the database. Then, create the datasource and instantiate the repository for testing. If database migration is being used, like as Flyway, perform the migration with the created datasource.

### Test

Finally, after all the previous steps, just test.

```
@Test
    fun findAllEvents() {

        val producerForm = ProducerForm(name = "name", email = "email@email.com", document = "123456")

        val producer = producerRepository.saveProducer(producerForm)

        val events = producer?.id?.let {
            listOf(
                    EventForm(name = "name", description = "description", date = LocalDate.parse("2020-02-18"), producer = it),
                    EventForm(name = "name 2", description = "description", date = LocalDate.parse("2020-02-18"), producer = it),
                    EventForm(name = "name 3", description = "description", date = LocalDate.parse("2020-02-18"), producer = it)
            )
        }

        events?.forEach {
            eventRepository.saveEvent(it)
        }

        val eventsResult = eventRepository.findAllEvents()

        assertThat(eventsResult).hasSize(3)
    }
```

## Conclusion

In this article, we saw what Testcontainer is and how this library facilitates the creation of integrated tests using docker images to keep the production and development environments as cohesive as possible.
