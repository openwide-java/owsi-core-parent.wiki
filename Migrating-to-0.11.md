QueryDsl
====
 * the root package has changed
 * the general logic is now `query.select(...).from(...).fetch()`
  * `count()` -> `fetchCount()`
  * `uniqueResult()` -> `fetchOne()`
  * `singleResult()` -> `fetchFirst()`
  * `fetch().fetchAll()` -> `fetchJoin().fetchAll()`
 * `query.map(keyExpression, valueExpression)` becomes `query.select(GroupBy.groupBy(key).as(value))`

Hibernate
===

 * You may run into an issue if you've got PostgreSQL indexes on computed expressions. You'll need to remove them until [HHH-10191](https://hibernate.atlassian.net/browse/HHH-10191) has been solved.
 * When using `javax.persistence.Index` with Hibernate, now the column names in columnList are *really* column names, not some mix-up of physical and logical names: if you had written myEmbeddable.myProperty_id, it becomes myEmbeddable_myProperty_id (or whatever name your column has)

Hibernate Search & Lucene
===
 * `Sort.STRING` is now `Sort.Type.STRING`
 * Dates are now stored as `Long` so you need to sort them using `Sort.Type.LONG`
 * Lucene has been upgraded. You will have to wipe clean your indexes and reindex everything.

Wicket
===

 * You no longer need to depend on `fr.openwide.core.components:000-owsi-core-component-wicket-override`. Plus, it will probably harm to do so. Just remove this dependency.

Configuration
===

 * Replace this : `hibernate.search.analyzer=org.hibernate.search.util.impl.PassThroughAnalyzer` with this `hibernate.search.analyzer=org.apache.lucene.analysis.core.KeywordAnalyzer`
 * The content of configuration-private.properties should be:
```
hibernate.implicit_naming_strategy=fr.openwide.core.jpa.hibernate.model.naming.ImplicitNamingStrategyLegacyJpaComponentPathImpl
hibernate.physical_naming_strategy=fr.openwide.core.jpa.hibernate.model.naming.PostgreSQLPhysicalNamingStrategyImpl
hibernate.id.new_generator_mappings=false
```