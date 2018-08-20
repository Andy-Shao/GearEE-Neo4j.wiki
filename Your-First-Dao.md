# Build your first Dao
This is an example, how you quick can do it.

## Firstly, your domain class
The domain class just need which is a pojo class. Your domain class should be a <b>java bean</b> class. For others is not the necessary.
``` java
@Data
public class ApiKey {
  private String apiName;
  private String systemAlias;
}

@Data
@EqualsAndHashCode(callSuper = true)
public class Api extends ApiKey{
  private String apiDescription;
}
```
## Then, your dao class
Similar with Mybatis. Simple & easy to use.
``` java
@Neo4jDao
public interface ApiDao {
  @Match(sql = "MATCH (n: Api {systemAlias: #{pk.systemAlias}, apiName: #{pk.apiName}}) RETURN n")
  Optional<Api> findByPk(@Param("pk") ApiKey apiKey);

  @Create(sql = "CREATE (n:Api) SET n.systemAlias = #{api.systemAlias}, n.apiName = #{api.apiName} RETURN n")
  Optional<Api> save(@Param("api) Api api);

  default Optional<Api> trySaveOrFind(Api api) {
    Optional<Api> inDb = findByPk(api);
    return inDb.isPresent() ? inDb : save(api);
  }
}
```