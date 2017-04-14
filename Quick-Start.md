## Add Dependencies
Add laputa-service and spring-context (and logger) to your classpath, e.g. for Maven projects:
```
    <dependency>
      <groupId>com.orctom.laputa</groupId>
      <artifactId>laputa-service</artifactId>
      <version>${laputa.version}</version>
    </dependency>
    <dependency>
      <groupId>org.springframework</groupId>
      <artifactId>spring-context</artifactId>
      <version>4.2.6.RELEASE</version>
    </dependency>
    <dependency>
      <groupId>ch.qos.logback</groupId>
      <artifactId>logback-classic</artifactId>
      <version>1.1.7</version>
    </dependency>
```

## Main Class
The main class is the one to bootstrap the service, quite similar with `SpringBoot`'s startup class.
It needs to be a `Configuration` class, with `ComponentScan`.

Main Class:
```
@Configuration
@ComponentScan({
    "com.orctom.laputa.service.example"
})
public class SampleServer {

  @Bean
  public DataSource getDataSource() {
    return ...;
  }

  public static void main(String[] args) {
    LaputaService.getInstance().run(SampleServer.class);
  }
}
```

## Configure
laputa-service is expecting a configure file named `application.conf`, which is format of [HOCON](https://github.com/typesafehub/config#using-hocon-the-json-superset).

application.conf:
```
server {
  ...
  https {
    port = 7443
    privateKey = "ssl/private.key"
    certificate = "ssl/certificate.crt"
  }
  ...
}
```

## Controller
Controllers have to be injected into Spring's container by `@Controller` annotation, then you can put `@Path` annotations on controller classes and their methods, to tell the framework which URL or URL pattern that been annotated method is to process.

Sample Controller:
```

@Controller
@Path("/product")
public class ProductController {

  @Inject
  private ProductService productService;

  @Path("/categories")
  public List<Category> categories() {
    return productService.getCategories();
  }

  @Path("/{skuId}")
  public SKU sku(@Param("skuId") String skuId) {
    return productService.getSKU(skuId);
  }
}
```
