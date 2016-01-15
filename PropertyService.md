**TODO: finalize this documentation and refine the [[migration guide|Migrating to 0.11]].**

***

## About

OWSI-Core comes with a property service allowing to define and use properties of the application in a simple way.

## Architecture

Both immutable and mutable properties are handled. Immutable properties (<code>ImmutablePropertyId</code>) are linked to <code>configuration.properties</code>. Mutable properties (<code>MutablePropertyId</code>) are stored in database in table <code>Parameter</code> as <code>String</code>.

<code>Convereter</code> from Guava is used to retrieve and set a property. <Code>Function</code> can be used for an immutable property since it is a one-way use (no update).

## Property Id

A property id represents a property and will be registered later.

```java
public final class YourAppCorePropertyIds {

	public static final ImmutablePropertyId<Integer> CORE_IMMUTABLE_INTEGER_PROPERTY = new ImmutablePropertyId<Integer>("core.immutable.integer.property");
	public static final ImmutablePropertyId<MyType> CORE_IMMUTABLE_MYTYPE_PROPERTY = new ImmutablePropertyId<String>("core.immutable.mytype.property");

	public static final MutablePropertyId<String> CORE_MUTABLE_STRING_PROPERTY = new MutablePropertyId<String>("core.mutable.string.property");

}
```

```java
public final class YourAppWebappPropertyIds {

	public static final ImmutablePropertyId<Long> WEBAPP_IMMUTABLE_LONG_PROPERTY = new ImmutablePropertyId<Long>("webapp.immutable.long.property");
	public static final ImmutablePropertyId<MyType> WEBAPP_IMMUTABLE_MYTYPE_PROPERTY = new ImmutablePropertyId<String>("webapp.immutable.mytype.property");

	public static final MutablePropertyId<String> WEBAPP_MUTABLE_STRING_PROPERTY = new MutablePropertyId<String>("webapp.mutable.string.property");

}
```

Immutable property: the key must represents an entry in <code>configuration.properties</code> file.

Mutable property: the key is the entry in the table <code>Parameter</code>.

## Configuration

In your <code>core</code> module set up a JavaConfig as following:

```java
@Configuration
public class YourAppCoreApplicationPropertyConfig extends AbstractApplicationPropertyConfig {

	@Override
	public void register(IPropertyRegistry registry) {
		// register core properties here
	}

}
```

In your <code>webapp</code> module set up a JavaConfig as following:

```java
@Configuration
public class YourAppWebappApplicationPropertyRegisterConfig extends AbstractApplicationPropertyRegistryConfig {

	@Override
	public void register(IPropertyRegistry registry) {
		// register webapp properties here
	}

}
```

<code>IPropertyRegistry</code> provides a bunch of methods to register properties.

**Warning** do not use <code>AbstractApplicationPropertyConfig</code> twice since it defines some singleton beans.

## Register

### Important note

It is strongly recommended to define a default value for collection properties in order to always get a collection even if the value is `null`.

**Basic immutable property**
```java
public static final ImmutablePropertyId<String> MAINTENANCE_URL = new ImmutablePropertyId<>("maintenance.url");
```
```java
propertyService.registerString(MAINTENANCE_URL);
```
**Immutable property with custom converter/function**
```java
public static final ImmutablePropertyId<Date> DATE_PICKER_RANGE_MAX_DATE = new ImmutablePropertyId<>("datePicker.range.max.yearsFromNow");
```
```java
propertyService.registerImmutable(DATE_PICKER_RANGE_MAX_DATE, new Function<String, Date>() {
	@Override
	public Date apply(String input) {
		Integer years = Ints.stringConverter().convert(input);
		if (years == null) {
			return null;
		}
		return DateUtils.truncate(
				DateUtils.addYears(new Date(), years),
				Calendar.DAY_OF_MONTH
		);
	}
});
```
**Mutable property with dynamic key with default value**
```java
public static final MutablePropertyIdTemplate<Boolean> DATA_UPGRADE_DONE_TEMPLATE = new MutablePropertyIdTemplate<>("dataUpgrade.%1s");
public static final MutablePropertyId<Boolean> dataUpgrade(IDataUpgrade dataUpgrade) {
	return DATA_UPGRADE_DONE_TEMPLATE.create(dataUpgrade.getName());
}
```
```java
propertyService.registerBoolean(DATA_UPGRADE_DONE_TEMPLATE, false);
```
**Property - enum**
```java
public static final ImmutablePropertyId<Environment> ENVIRONMENT = new ImmutablePropertyId<Environment>("environment");
```
```java
propertyService.registerEnum(ENVIRONMENT, Environment.class, Environment.production);
```
**Property - collection**
```java
public static final ImmutablePropertyId<List<MediaType>> FICHIER_PIECE_JOINTE_MEDIA_TYPES = new ImmutablePropertyId<>("fichier.pieceJointe.mediaTypes");
```
```java
propertyService.register(FICHIER_PIECE_JOINTE_MEDIA_TYPES, new StringCollectionConverter<>(Enums.stringConverter(MediaType.class), Suppliers2.<MediaType>arrayList()));
```

## Use

```java
@Autowired
private IPropertyService propertyService;

// ...

propertyService.get(YourAppCorePropertyIds.CORE_IMMUTABLE_MYTYPE_PROPERTY);

// ...

propertyService.set(YourAppCorePropertyIds.CORE_MUTABLE_STRING_PROPERTY, "NewValue");

```