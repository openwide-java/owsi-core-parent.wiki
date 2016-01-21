This page explains how to display collections using OWSI-Core. Several methods are provided, ordered from easiest to the hardest: use the first that fits, so as to avoid unnecessary complexity.

# Renderers

Renderers offer a way to build a non-HTML string from a given `Collection<T>` or `IModel<? extends Collection<T>>`.

## When to use it

You should use renderers when:

 * Your expected output has a very simple structure
 * Your expected output does not require HTML (be warned that this excludes any kind of line break, since this would require a `<br>` or `<p>`)
 * Requirements are very unlikely to change in the future to require HTML inside the output
 
If you need more complex output, go for the [DataTableBuilder](#datatablebuilder) or [RefreshingViews](refreshingviews).

## Examples

### Building the renderer

```java 
Renderer<Iterable<? extends MyItem>> collectionRenderer = Renderer.fromJoiner(
		Joiners.Functions.onComma(),
		MyItemRenderer.get()
);
```

### Using the renderer

#### In a label

```java
IModel<Set<MyItem>> myModel = /* ... */;
add(new CoreLabel("id", collectionRenderer.asModel(myModel))); // Will display "item1, item2, item3"
```

### In a StringResourceModel

`*.properties`:

```
my.resource.key=List value: {0}
```

Java:
```java
IModel<Set<MyItem>> myModel = /* ... */;
IModel<String> stringModel = new StringResourceModel("my.resource.key")
		.setParameters(collectionRenderer.asModel(myModel));
add(new CoreLabel("id", stringModel))); // Will display "List value: item1, item2, item3"
```

### In an error message

TODO. Just use `Component.getString()`

# DataTableBuilder

The DataTableBuilder offers the simplest way to build a HTML table, quick & clean.

## When to use it?

In order to use DataTableBuilers, the component you want to build must meet the following requirements:

 * The expected output must be a HTML table
 * The data model must be some kind of collection of elements (a `IDataProvider` or a `IModel<? extends Collection<?>>`) 
 * There must be one row in the table's body for each element in the data model (paging aside)
 * There must be a pre-defined, static maximum number of columns. Some columns may get hidden dynamically. For instance, you can't have one column for each element of an `IModel<? extends Collection<?>>` if this model's content may change between ajax refreshes.

If all of the above seems fine to you, then go ahead with the `DataTableBuilder`. Otherwise, you may still use [RefreshingViews](#refreshingviews).
 
## Overview

TODO

## Input Data

TODO

## Customization

TODO

### Adding components around the table 

TODO

# RefreshingViews

Wicket's `RefreshingView`s are a lower-level way of displaying collections.

## When to use it?

Whenever you can't use the `DataTableBuilder`:

 * You don't want a HTML table, but just some repeating `div`s or `li`s (or anything else, really)
 * You want a HTML table, but it's too complex and can't be built using the `DataTableBuilder`

## Overview

`RefreshingView`s are generally used this way:

Panel's HTML:

```html
...

<div wicket:id="item">
	<span wicket:id="content1" />
	<wicket:container wicket:id="content2" />
</div>
...
```

Panel's Java:

```java
add(new DataView<MyItem>("item", dataProvider) {
	@Override
	public void populateItem(final Item<MyItem> item) {
		item.add(new Label("content1", new ResourceModel("some.resource.key"));
		item.add(new SomePanel("content2", item.getModel());
	}
})
```

## Which subclass to use?

It depends on your data.

 * For a `IDataProvider`, use a `DataView`
 * For a `IModel<? extends Collection<T>>`:
  * If `T` extends `GenericEntity`, then use one of the `GenericEntity(Collection|List|Set|SortedSet)View`
  * Otherwise, if `T` is safely serializable (like an `enum`, for instance), then use one of the
  `SerializedItem(Collection|List|Set|SortedSet)View`
  * Otherwise, if you've got your own model implementation for type `T`, then extend AbstractGenericCollectionView
  (`PageableListView` if you need paging) and define `getItemModel(T)`.
  `SerializedItem(Collection|List|Set|SortedSet)View`
  * Otherwise, you may still use  of the `IndexedItemListView`. **Be warned**, though, that
  with this view, you may run into issues if you implement user operations on the element's models (like opening a
  modal, or removing an element) and if your underlying collection's content changes between the initial page rendering
  and the user request: the operation may end up being executed on the wrong item.

Please note that among the above, `DataView` and the various flavors of `*ListView` are the only one to provide a
paging mechanism.

Wicket also offers various types of built-in `RefreshingView`s, but the above should encompass most common needs.

Whenever you use one of Wicket's built-in `RefreshingView`s, make sure that you explicitely define the item model so
that you won't end up with the same disadvantages as `IndexedItemListView` (see above).

# ~~`AbstractGenericItemListPanel`~~ and ~~`GenericPortfolioPanel`~~ (don't use this)

These classes should not be used anymore. Anything you can do with a `GenericPortfolioPanel`, you can also do it with a `DataTableBuilder` or (worst case) with `RefreshingView`s.
