This guide aims at helping OWSI-Core users migrate an application based on OWSI-Core 0.11 to OWSI-Core 0.12.

**In order to migrate from an older version of OWSI-Core, please refer to [[Migrating to 0.11]] first.**

Tools
===

## Animal sniffer

JDK level validation using [Animal sniffer](http://www.mojohaus.org/animal-sniffer/animal-sniffer-maven-plugin/) is now enabled by default. This will probably force you to use JDK7 to build your project.

If the default JDK version (1.7) does not suit you, you should:

 * change the value of the `jdk.version` property (as usual)
 * and change the value of the `jdk.signature.artifactId` property to match one of the artifacts found here: http://search.maven.org/#search|ga|1|g%3A%22org.codehaus.mojo.signature%22

If this is somehow impossible and you want to disable these checks completely, you should disable the Animal Sniffer execution with id "check-java-version".

External changes (libraries)
===

## Spring & Spring Security

 * change the `-4.0.xsd` schema to `-4.1.xsd` (Spring Security namespaces)
 
Internal changes
===

## Core

 * Some classes' attributes have been renamed:
  * `GenericEntityReference.getEntityId()` became `GenericEntityReference.getId()`
  * `GenericEntityReference.getEntityClass()` became `GenericEntityReference.getType()`
  * `HistoryValue.getEntityReference()` became `HistoryValue.getReference()`
  * This could cause column name changes in your schema
  * See https://github.com/openwide-java/owsi-core-parent/commit/33173617a905bdb110ee840acdad46fd20127b7f for details

## Security

The unauthorized access mechanisms have been revamped, for more consistency:

 * `AccessDeniedPage` is now accessed whenever a Wicket authorization error occurs.
 * It is now clearer that `AccessDeniedPage` is **not** used when an anonymous user tries to access a protected resource.
 * OWSI-Core's own redirection mechanism has been deprecated in favor of more standard ones (Wicket's and Spring Security's). On this particular subject, see [[UI Redirecting]].

In order for your application to continue to work properly:

 * You will need to add both `REQUEST` and `FORWARD` dispatchers to your Wicket application's filter mapping, so that Spring Security may forward requests when an access is denied.

   This:
   ```
	<filter-mapping>
		<filter-name>MyApplication</filter-name>
		<url-pattern>/*</url-pattern>
	</filter-mapping>
   ```

   will have to become this:

   ```
	<filter-mapping>
		<filter-name>MyApplication</filter-name>
		<url-pattern>/*</url-pattern>
		<dispatcher>REQUEST</dispatcher>
		<dispatcher>FORWARD</dispatcher>
	</filter-mapping>
   ```
 * If you overrode the default exception mapper, and you did not extend `CoreDefaultExceptionMapper` you may want to add this at the very top of your `map` method, outside of any `try` block:

   ```
		if (e instanceof AuthorizationException) {
			throw new AccessDeniedException("Access denied by Wicket's security layer", e);
		}
   ```

   This will translate a wicket exception into something Spring Security can understand.

 * If you overrode the default exception mapper, and you **did** extent `CoreDefaultExceptionMapper`, beware that your call to `super.map(e)` may now throw an `org.springframework.security.access.AccessDeniedException` which should not be caught. Ensure this call is made outside of a `try` block.

## Webapp

 * Some more logs have been added to `GenericEntityModel` and `AbstractThreadSafeLoadableDetachableModel`. See https://github.com/openwide-java/owsi-core-parent/wiki/UI-Models#debugging for more information.
 * `IFormModelValidator` now extends `IDetachable`. You should implement `detach` as necessary.
 * `ModelValidatingForm.addFormModelValidator(IFormModelValidator, IFormModelValidator ...)` has been renamed to simply `add`.
 * `ModelValidatingForm.addFormModelValidator(Collection)` has been removed.
 * `GenericEntityCollectionView` has been deprecated in favor of the more generic `CollectionView`. See `GenericEntityCollectionView`'s javadoc for information on migrating existing code.
 * `SerializedItemCollectionView` has been deprecated in favor of the more generic `CollectionView`. See `SerializedItemCollectionView`'s javadoc for information on migrating existing code.
 * `GenericEntity` collection models (`GenericEntityArrayListModel`, `GenericEntityTreeSetModel`, ...) have been deprecated in favor of the more generic `CollectionCopyModel`. See each older model's javadoc for information on migrating existing code.
 * `IWicketContextExecutor` has been deprecated in favor of the more flexible `IWicketContextProvider`. Here are the main consequences to existing applications:
   * An object of type `IWicketContextProvider` is now available in the Spring context. You may `@Autowire` it in your own beans, or redefine it by overriding `fr.openwide.core.wicket.more.config.spring.AbstractWebappConfig.wicketContextProvider(WebApplication)` in your own webapp configuration.
   * The signature of `fr.openwide.core.wicket.more.config.spring.AbstractWebappConfig.wicketContextExecutor(WebApplication)` has changed and is now `fr.openwide.core.wicket.more.config.spring.AbstractWebappConfig.wicketContextExecutor(IWicketContextProvider)`. It cannot be overridden anymore. Please override `fr.openwide.core.wicket.more.config.spring.AbstractWebappConfig.wicketContextProvider(WebApplication)` instead.
   * Classes extending `AbstractWicketRendererServiceImpl`, `AbstractNotificationContentDescriptorFactory`, `AbstractNotificationUrlBuilderServiceImpl`, `AbstractNotificationPanelRendererServiceImpl` must now provide a `IWicketContextProvider` to their super constructor instead of a `IWicketContextExecutor`.
   * Classes extending `AbstractBackgroundWicketThreadContextBuilder` should instead rely on a `IWicketContextProvider`.
   * Classes relying on a `IWicketContextExecutor` should instead rely on a`IWicketContextProvider`. Here are a few examples of code refactoring:

		```
		String result = wicketExecutor.runWithContext(
			new Callable<String>() {
				public String call() throws Exception {
					return doSomethingThatRequiresAWicketContext();
				}
			},
			locale
		);
		```
	
		becomes
	
		```
		String result;
		try (ITearDownHandle handle = wicketContextProvider.context(locale).open()) {
			result = doSomethingThatRequiresAWicketContext();
		}
		```
	
		 And if you really must use a `Callable`:
	
		```
		String result = wicketExecutor.runWithContext(someCallable, locale);
		```
	
		becomes
	
		```
		String result = wicketContextProvider.context(locale).run(someCallable);
		```
 * `IOneParameterConditionFactory`, `IOneParameterModelFactory`, `AbstractOneParameterConditionFactory` and `AbstractOneParameterModelFactory` have been deprecated and replaced by `IDetachableFactory` and `AbstractDetachableFactory`. See their respective Javadoc for more information on migrating existing code.