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
 * `StringResourceModel` now has a fluid API: you should use `setModel`, `setParameters` and `setDefaultValue`
 * you need to look for `href=""` in the code (especially on modals links): the click event is not blocked by Wicket anymore

Spring & Spring Security
===

 * in `security-http`, `use-expressions` is now `true` by default. Thus, you have to use expressions like `hasRole('xxx')` and `permitAll` or define it explicitely to `false`. Be careful that the error is triggered only when you effectively access a secured page.
 * change the `-4.0.xsd` schema to `-4.2.xsd` (Spring namespaces)
 * change the `-3.2.xsd` schema to `-4.0.xsd` (Spring Security namespaces) - obviously, you need to follow the order
 * in `security:http`, you need to add:
```xml
<security:headers disabled="true"/>
<security:csrf disabled="true"/>
```

Configuration
===

 * Replace `org.hibernate.type.StringClobType` mentions by `fr.openwide.core.jpa.hibernate.usertype.StringClobType` or better `TypeDefinitions.STRING_CLOB`
 * Replace this : `hibernate.search.analyzer=org.hibernate.search.util.impl.PassThroughAnalyzer` with this `hibernate.search.analyzer=org.apache.lucene.analysis.core.KeywordAnalyzer`
 * The content of configuration-private.properties should be:
```
hibernate.implicit_naming_strategy=fr.openwide.core.jpa.hibernate.model.naming.ImplicitNamingStrategyLegacyJpaComponentPathImpl
hibernate.physical_naming_strategy=fr.openwide.core.jpa.hibernate.model.naming.PostgreSQLPhysicalNamingStrategyImpl
hibernate.id.new_generator_mappings=false
```

Database
===

 * The hash generated for foreign key constraints name has changed. Therefore, you will probably end up with duplicate foreign keys. After checking that this is effectively the case, you can use the following query to generate a cleanup script:
```sql
SELECT
	'ALTER TABLE ' || pclsc.relname || ' DROP CONSTRAINT ' || pc.conname || ';'
FROM 
    (
    SELECT
         connamespace,conname, unnest(conkey) as "conkey", unnest(confkey)
          as "confkey" , conrelid, confrelid, contype
     FROM
        pg_constraint
    ) pc
    JOIN pg_namespace pn ON pc.connamespace = pn.oid
    -- and pn.nspname = 'panmydesk4400'
    JOIN pg_class pclsc ON pc.conrelid = pclsc.oid
    JOIN pg_class pclsp ON      pc.confrelid = pclsp.oid
    JOIN pg_attribute pac ON pc.conkey = pac.attnum    and pac.attrelid =       pclsc.oid
    JOIN pg_attribute pap ON pc.confkey = pap.attnum and pap.attrelid = pclsp.oid
WHERE pc.conname ilike 'fk\_%' or pc.conname ilike '%_fkey'
ORDER BY pclsc.relname;
```
 * If the application is old, you might even have a third naming scheme which you can detect with the following query:
```sql
SELECT
	'ALTER TABLE ' || pclsc.relname || ' DROP CONSTRAINT ' || pc.conname || ';'
FROM 
    (
    SELECT
         connamespace,conname, unnest(conkey) as "conkey", unnest(confkey)
          as "confkey" , conrelid, confrelid, contype
     FROM
        pg_constraint
    ) pc
    JOIN pg_namespace pn ON pc.connamespace = pn.oid
    -- and pn.nspname = 'panmydesk4400'
    JOIN pg_class pclsc ON pc.conrelid = pclsc.oid
    JOIN pg_class pclsp ON      pc.confrelid = pclsp.oid
    JOIN pg_attribute pac ON pc.conkey = pac.attnum    and pac.attrelid =       pclsc.oid
    JOIN pg_attribute pap ON pc.confkey = pap.attnum and pap.attrelid = pclsp.oid
WHERE char_length(pc.conname) = 18 and pc.conname ilike 'fk%'
ORDER BY pclsc.relname;
```