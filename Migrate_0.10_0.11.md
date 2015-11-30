QueryDsl
====

 * `query.map(keyExpression, valueExpression)` becomes `query.select(GroupBy.groupBy(key).as(value))`

Hibernate
===

 * When using `javax.persistence.Index` with Hibernate, now the column names in columnList are *really* column names, not some mix-up of physical and logical names: if you had written myEmbeddable.myProperty_id, it becomes myEmbeddable_myProperty_id (or whatever name your column has)