This page explains how to query data using OWSI-Core.

# Providing access to your queries in the web application

## Through an `IQuery` (`ISearchQuery`)

TODO explain that this should be chosen when there are no (or very few) mandatory parameters but numerous optional parameters

## Through a service

TODO explain use cases (when no paging is necessary or when IQuery is not appropriate)

TODO mention the case of statistics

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

### QueryDSL tips

#### Generating maps and tables

In order to generate a map, use this syntax:

```
return new JPAQuery<>(getEntityManager())
		.from(QUser.user)
		.groupBy(QUser.user.gender)
		.orderBy(QUser.user.gender.asc())
		.transform(GroupBy2.transformer(GroupBy.sortedMap(QUser.user.gender, QUser.user.count().intValue())));
```

If you need a `com.google.common.collect.Table<R, C, V>` instead of a `Map`, you may use `GroupBy2.table` or `GroupBy2.sortedTable` instead of `GroupBy.sortedMap`.

If the keys in database are too precise, and you want to perform another aggregation on the Java side (for instance turning day-precise dates into weeks), you may use the following syntax:

```
return new JPAQuery<>(getEntityManager())
		.from(QUser.user)
		.groupBy(QUser.user.gender, QUser.user.creationDate)
		.orderBy(QUser.user.gender.asc(), QUser.user.creationDate.asc())
		.transform(GroupBy2.transformer(GroupBy2.table(
				QUser.user.gender,
				new MappingProjection<Date>(Date.class, QUser.user.creationDate) {
					private static final long serialVersionUID = 1L;
					@Override
					protected Date map(Tuple row) {
						return DateDiscreteDomain.weeks().alignPrevious(row.get(0, Date.class));
					}
				},
				/**
				  * We sum twice: once in the SQL query (for each date) and once in Java (for each week).
				  * We could have summed only in Java, but it would be sub-optimal if
				  * many user are created each day.
				  * The even better solution would have been to group by week in the SQL query,
				  * but unfortunately it's not easy to do with JPQL.
				  */
				GroupBy.sum(QUser.user.count().intValue())
		)));
```

### Lucene (Hibernate Search) querying

TODO Hibernate Search DSL

TODO QueryDSL-HibernateSearch ?
