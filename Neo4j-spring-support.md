# Require
* Base on Spring-boot 1.5.x
* Support autoConfig in system

# Config Demo
```java
@Configuration
@EnableNeo4jDao(packageClasses = ApiDao.class)
public class Neo4jConfiguration {
  @Bean
  public class AuthToken neo4jAuthToken(){
    return AuthTokens.basic("your.username", "your.password");
  }
}
```