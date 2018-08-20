# Build your first Dao
This is an example, how you quick can do it.

## Firstly, your domain class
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