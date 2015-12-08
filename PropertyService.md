**TODO: finalize this documentation and refine the [[migration guide|Migrating to 0.11]].**

***

Replace <code>ParameterServiceImpl</code> and <code>MyApplicationConfigurer</code> by <code>PropertyId</code> and <code>PropertyService</code> from OWSI-Core.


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