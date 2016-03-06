Nomikai Counter supports additional DB parameters.

**~/.nc/nc.properties**:
```properties
spring.data.mongodb.database=nomikai
spring.data.mongodb.port=27017
spring.data.mongodb.host=localhost
```

Restart application after changes it.

*NOTE:* `nc.properties` is created automatically at the first launch. When you update configuration before first launch, please create it manually.