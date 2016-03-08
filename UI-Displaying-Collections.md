This page explains how to display collections using OWSI-Core. Several methods are provided, ordered from easiest to the hardest: use the first that fits, so as to avoid unnecessary complexity.

# Data sources

## Choosing your implementation

There are several types of objects you may use to build an object that will make up the interface between your service/data layers and your view.

### When getting data from an entity

If you want to retrieve the data directly from an entity attribute (`myEntity.getMyCollection()`) you may use a `BindingModel`. See [[UI-Models]] for more information.

### When getting data from a service or `IQuery`

If you're not familiar with data querying in OWSI-Core, you probably should read [[Querying]] before going on.

#### Special case: `ISearchQuery`

If your query is an `ISearchQuery` (`AbstractHibernateSearchSearchQuery` or `AbstractJpaSearchQuery`), you may simply extend `AbstractSearchQueryDataProvider`. The typical implementation will:

 * define some `IModel` attributes and getters, for the search parameters. These models will be used in a form, so that the user may alter them.
 * implement `getSearchQuery` by:
   * calling `createSearchQuery()` with the query interface type (`IMyQuery.class`) as a parameter ;
   * and then calling methods on the resulting query in order to set the search parameters.

#### Other cases (service method call or non-search `IQuery`)

 * If your query uses paging (with an offset and a limit), you'd better define a `IDataProvider`. A good place to start is `LoadableDetachableDataProvider`, which you should try extending. Also, see [[UI-Models]] for more information on `LoadableDetachableDataProvider` and its caveats.
 * If your query has no paging feature, you may simply define your own `IModel<WhateverCollectionType<T>>`. A good place to start is `LoadableDetachableModel`, which you should try extending.  Also, see [[UI-Models]] for more information on `LoadableDetachableModel` and its caveats.

# Renderers

Renderers offer a way to build a non-HTML (plain text) string from a given `Collection<T>` or `IModel<? extends Collection<T>>`.

## When to use it

You should use renderers when:

 * Your expected output has a very simple structure
 * Your expected output does not require HTML (be warned that this excludes any kind of line break, since this would require a `<br>` or `<p>`)
 * Requirements are very unlikely to change in the future to require HTML inside the output
 
If you need more complex output, go for the [DataTableBuilder](#datatablebuilder) or [RefreshingViews](#refreshingviews).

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
 * The data source must be some kind of collection of elements (a `IDataProvider`, a `IModel<? extends Collection<?>>` or a `ISequenceProvider`) 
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

Compared to the `DataTableBuilder`, the `RefreshingView`s are a lower-level way of displaying collections.

## When to use it?

Whenever you can't use the `DataTableBuilder`:

 * You don't want a HTML table, but just some repeating `div`s or `li`s (or any other markup, really)
 * You want a HTML table, but it's too complex and can't be built using the `DataTableBuilder`. For example you may need multiple `<tr>` for each element in your collection, or you may need to repeat columns instead of rows.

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
add(new SubclassOfRefreshingView<MyItem>("item", dataProvider) {
	@Override
	public void populateItem(final Item<MyItem> item) {
		item.add(new Label("content1", new ResourceModel("some.resource.key"));
		item.add(new SomePanel("content2", item.getModel());
	}
})
```

## Which view to use?

It depends on you data source:

 * for a `IDataProvider`, use a `SequenceView` (or wicket's `DataView`, which for now should do the same job, but may not gain as much features as SequenceView in the future).
 * for a `ISequenceProvider`, use a `fr.openwide.core.wicket.more.markup.repeater.sequence.SequenceView`
 * for a `ICollectionModel<T, ?>`, use a `fr.openwide.core.wicket.more.markup.repeater.collection.CollectionView`.
 * for a `IMapModel<K, V, ?>`, use a `fr.openwide.core.wicket.more.markup.repeater.map.MapView`.
 * for a `IModel<? extends Collection<T>>`, use a `fr.openwide.core.wicket.more.markup.repeater.collection.CollectionView`. You will need to provide a factory for the collection item models. (see [below](#item-models)).
 * for a `IModel<? extends Map<K, V>>`, use a `fr.openwide.core.wicket.more.markup.repeater.map.MapView`. You will need to provide a factory for the map key models (see [below](#item-models)).

Please note that all of the above provide a paging mechanism, but it will only be efficient if your data source is a properly implemented `IDataProvider` or `ISequenceProvider`. Otherwise, the whole data set will be loaded, and then reduced to the current page's data.

## Item models

The `RefreshingView`s need to obtain a reference to the collection's item model, in order to handle manipulations of this item (for instance, a click on a button in a table row mapped to an item).

The way you will implement the "item model factory" will depend on your data source:

 * With Wicket's built-in `IDataProvider`, the `IDataProvider` itself will provide the item model through its `model(T)` method. This method is the "item model factory".
 * With OWSI-Core's `ISequenceProvider` the provided items are already wrapped in models: the `iterator(long, long)` method returns an `Iterator<? extends IModel<T>>`. The `ISequenceProvider` itself is the "item model factory". This also applies to `ICollectionModel` and `IMapModel`.
 * With an `IModel<? extends Collection<T>>` (be it a `LoadableDetachableModel`, a `BindableModel`, or anything else), nothing in the data source itself allows to build item models. That's why most views defined above require you to provide a `Function<? super T, ? extends IModel<T>>` that will serve as an "item model factory".
 
 When a `Function<? super T, ? extends IModel<T>>` is required, you may:
 
 * Use `GenericEntityModel.factory()` if your items are `GenericEntity`s
 * Use `Models.serializableModelFactory()` if your items are serializable (`Integer`, `String`, enums, ...)
 * Define your own function if none of the above suits your needs. Take care to make the `Function` also implement `Serializable`, since it will be serialized with the page after the response.

# For more advanced needs

Wicket also offers various types of built-in `RepeatingViews`s, but the above should encompass most common needs. Only use these views as a fallback if the above clearly won't do.

## `ListView` and `IndexedItemListView`

The main advantage of `ListView` is that you don't need to define a specific model for the collection items: they are (by default) mapped by their index to the collection model.

**Be warned**, though, that with this mechanism, you may run into issues if you implement user operations on the element's models (like opening a modal, or removing an element) and if your underlying collection's content changes between the initial page rendering and the user request: the operation may end up being executed on the wrong item (because the index may not point the the same collection element anymore).

`ListView` and `IndexedItemListView` should be used very rarely, and only if you really know what you're doing.

# ~~`AbstractGenericItemListPanel`~~ and ~~`GenericPortfolioPanel`~~ (don't use this)

These classes should not be used anymore. Anything you can do with a `GenericPortfolioPanel`, you can also do it with a `DataTableBuilder` or (worst case) with `RefreshingView`s.

These classes are kept as-is in order to avoid major refactorings in older projects.
