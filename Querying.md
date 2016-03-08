This page explains how to query data using OWSI-Core.

# Providing access to your queries in the web application

## Through an `IQuery` (`ISearchQuery`)

TODO explain that this should be chosen when there are no (or very few) mandatory parameters but numerous optional parameters

## Through a service

TODO explain use cases (when no paging is necessary or when IQuery is not appropriate)

# Implementing your queries

## Search queries (`ISearchQuery`)

### AbstractHibernateSearchSearchQuery

TODO

### AbstractJpaSearchQuery

TODO

## Lower-level solutions (service and DAO methods)

### JPA querying

TODO QueryDSL-JPA

### Native SQL querying

TODO QueryDSL-SQL, Hibernate native SQL

### Lucene (Hibernate Search) querying

TODO Hibernate Search DSL

TODO QueryDSL-HibernateSearch ?
