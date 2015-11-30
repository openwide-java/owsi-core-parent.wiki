# Hibernate Interceptors

You can declare Spring managed Hibernate interceptors by adding an `hibernateInterceptor()` method in `YourAppCoreCommonJpaConfig`:

```java
        @Bean
        public Interceptor hibernateInterceptor() {
                return new ChainedInterceptor()
                                .add(new YourInterceptor());
        }
```

The `ChainedInterceptor` is a class we provide to be able to chain multiple Hibernate interceptors.