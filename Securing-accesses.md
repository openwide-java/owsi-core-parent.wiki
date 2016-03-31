This page explains how to ensure that parts of your application (pages, buttons, resources, but also Spring services) are only accessible by entitled users.

# Principles

## Security model

TODO define terms such as roles/authorities, permissions, users, groups

## Architecture

OWSI-Core's security layer is powered by [Spring Security](http://projects.spring.io/spring-security/).

TODO define the various services and components (permission evaluators in particular)

# Attributing permissions

TODO how to define roles, permissions (constants + expressions), permission evaluators, how to map roles/permissions to users, ...

# UI layer

## General configuration

The general web application security configuration is generally located in a class named `<YourApp>WebappSecurityConfig`.

This class generally refers to an XML file (`security-web-context.xml`) whose content defines:

 * security-related beans
 * required roles for each page (or set of pages, by using regular expressions)
 * login workflow (login page, login failure page, login success page)
 * denied access behavior
 * session restrictions (such as a maximum number of simultaneous sessions)

The official documentation about the format of this file may be found there: http://docs.spring.io/spring-security/site/docs/4.0.x/reference/html/ns-config.html

## Page and resource access

### Simple, coarse-grained configuration

You may define, for a given page or resource, which roles or global permissions are required in order to access it.

This is simply done by adding the `@AuthorizeInstantiation` (for roles) or `@AuthorizeInstantiationIfPermission` (for global permissions) on the page's class. For resources, you must use `@AuthorizeResource` instead, and you may not rely on permissions (only roles).

Be aware that, while more annotations are available (`@AuthorizeAction` and `@AuthorizeActionIfPermission` in particular), their use is discouraged because they add restrictions which cannot be checked until the very last moment. This prevents in particular from disabling links to inaccessible pages (because, when rendering the link, the page is not yet instantiated and thus we can't check action permissions on this page).

### Advanced, fine-grained configuration

Most of the time, you will use link descriptors (see [[UI-Links]]) in order to provide access to pages or resources.

Link descriptors allow to define arbitrary access restrictions (based on model objects, or on anything you want), and this includes in particular authorization restrictions.

For instance, this allows to make a link accessible only when the users has the "READ" permission on the parameter:

```java
public static final IOneParameterLinkDescriptorMapper<IPageLinkDescriptor, MyObject> MAPPER =
		new LinkDescriptorBuilder()
		.page(MyObjectPage.class)
		.model(MyObject.class)
				.permission(CorePermissionConstants.READ)
				.map(CommonParameters.ID).mandatory()
		.build();
```

You may also enforce checks on global permissions, by calling the `.permission` method before defining any parameter:

```java
public static final IOneParameterLinkDescriptorMapper<IPageLinkDescriptor, MyObject> MAPPER =
		new LinkDescriptorBuilder()
		.page(MyObjectPage.class)
		.permission(MyApplicationPermissionConstants.ACCESS_MY_OBJECT_PAGE)
		.model(MyObject.class)
				.map(CommonParameters.ID).mandatory()
		.build();
```

Please note that all of this also applies to resource link descriptors.

With this configuration, checks will be performed upon link rendering and upon page/resource instantiation:

 * when links are rendered, they will be automatically disabled or hidden if the user misses some roles or permissions
 * when the a page or resource is instantiated, it will use the link descriptor to extract parameters, which will trigger an exception and abort the page instantiation if the user misses some roles or permissions.

## Button/links access

When using links created from a link descriptor, if this link descriptor has been properly configured as explained above, the link will automatically be disabled whenever the user hasn't the required permissions.

For other links (external links for instance) or for buttons, ajax links, and so on, you may hide or disable these components using enclosure behaviors:

```java
final IModel<T> model = /*...*/; 
add(
		new AjaxLink("link", model) {
			/* ... */
		}
				.add(
						new EnclosureBehavior().condition(
								Condition.permission(model, MyApplicationPermissionConstants.MY_PERMISSION)
						)
				)
);
```

This will trigger server-side hiding, which will prevent users to trigger the server-side code even if they can guess and call the URL for each button: Wicket refuses to execute code on components that were hidden on the server side.

## Popups/modals access

For modals which require initialization before showing them, you should add an enclosure behavior on the opening link:

```java
MyModal editPopup = new MyModal("popup");
add(editPopup);

// The following code is potentially executed multiple times, for different models
final IModel<T> itemModel = /*...*/; 
add(
		new BlankLink("edit")
				.add(
					new AjaxModalOpenBehavior(editPopup, MouseEvent.CLICK) {
						private static final long serialVersionUID = 1L;
						@Override
						protected void onShow(AjaxRequestTarget target) {
							editPopup.init(itemModel.getObject());
						}
					}
				)
				.add(
						new EnclosureBehavior().condition(
								Condition.permission(model, MyApplicationPermissionConstants.MY_PERMISSION)
						)
				)
);
```

This ensures that the modal will be initially visible, but unusable (because it's not initialized), and that it will be "openable" if and only if at least one button is visible.

For modals whose content is fully determined by their main model, and which do not require initialization upon showing them, it is recommended to apply an enclosure behavior on the modal itself:

```java
IModel<T> model = /*...*/; 
MyModal editPopup = new MyModal("popup", model);
add(
		editPopup
				.add(
						new EnclosureBehavior().condition(
								Condition.permission(model, SIPermissionConstants.WRITE)
						)
				)
		new BlankLink("edit")
				.add(new AjaxModalOpenBehavior(editPopup, MouseEvent.CLICK))
);
```

This ensures that when the use has no access to the modal, even if the client tries to execute a manually-crafted ajax call to open the modal, the modal will be hidden on the server-side and wicket will thus trigger an error. 


# Service layer

TODO