`http://localhost/api/v1.0/hello/world` ==> `http://localhost:8080/api/v1.0/hello/world`

```
    @Bean
    public Docket api(){
        return new Docket(DocumentationType.SWAGGER_2)
                .select()
                .apis(RequestHandlerSelectors.any())
                .paths(PathSelectors.regex("/api/.*"))
                .build()
                .apiInfo(apiInfo());
    }
```
```
    @Bean
    public Docket api(){
        String host = "localhost:8080";//TODO: localhost:8080 写入到配置文件
        return new Docket(DocumentationType.SWAGGER_2).host(host)
                .select()
                .apis(RequestHandlerSelectors.any())
                .paths(PathSelectors.regex("/api/.*"))
                .build()
                .apiInfo(apiInfo());
    }
```