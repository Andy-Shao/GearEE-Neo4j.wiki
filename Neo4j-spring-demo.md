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

# How to run it
```java
@Service
public class MySerivce {
  @Autowired
  private ApiDao apiDao;
  @Autowired
  private Driver driver;

  public CompletionStage<Optional<Api>> findByPk(ApiKey key) {
    Session session = driver.session();
    Transaction tx = session.beginTransaction();
    ApiKey key = new ApiKey();
    key.setApiName("api001");
    key.setSystemAlias("my.system");
    CompletionStage<Optional<Api>> api = apiDao.findByPk(pk, tx);
    api.thenApplyAsync(op -> tx.commitAsync());
    return api;
  }
}
```