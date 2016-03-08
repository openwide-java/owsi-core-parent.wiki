This page explains the Wicket concept of models and details various types of models that you might use in your applications.

# What is an `IModel`?

TODO

## Special cases

### `IDataProvider`, `ISequenceProvider`

TODO YRO

Please note that in most cases, you should not have to implement an `ISequenceProvider` yourself: simply implementing an `IDataProvider` should do the job. This interface is available for very specific features, such as caching collection elements as implemented in `CollectionCopyModel`.

### `ICollectionModel`, `IMapModel`

TODO YRO

# Main use cases

## `BindingModel`

TODO YRO

## `BindableModel`

Feature not yet implemented in OWSI-Core. Will deprecate BindingModel in the context of forms. BindingModels may still be relevant in other, read-only panels.

TODO YRO

## `AbstractReadOnlyModel`

TODO YRO

## `LoadableDetachableModel` and `LoadableDetachableDataProvider`

`LoadableDetachableModel` and `LoadableDetachableDataProvider` are two abstract classes that provide a caching feature, so that the data they give access to is "loaded" on the first access, cached, and then returned as it was retrieved on the first access on every subsequent call, until `detach` is called.

This avoids repeated calls to the database during a single request/response cycle.

### Caching

As said above, `LoadableDetachableDataProvider` and `LoadableDetachableModel` will only execute the underlying query once per HTTP request, even if their data-access methods (`count`, `iterator`, `getObject`) are called multiple times. This is, in most cases, what you want.

However, in some very particular cases, you may have to first access the data source (`LoadableDetachableDataProvider` or `LoadableDetachableModel`), then change the underlying data (through a service call), then render the page. **Be warned** that in this case, the rendered data will be the data loaded before your change. If it's not what you want, then you should "refresh" the `LoadableDetachableXXX` explicitly by calling `detach()`.

### Modifying data

As usual, modifying the entities retrieved from the `LoadableDetachableDataProvider` or `LoadableDetachableModel` won't alter the database: you need to make service calls in order for these changes to be persisted.

Another thing that might be obvious: be aware that calls to `LoadableDetachableModel.setObject()` will, by default, only change the model value for the current request/response cycle. This is normal, because only you know what to do in order to persist this change.

If you want to persist your changes in database, then you should provide a method in your service layers that will do the work.

If you just want a cache that spans multiple requests, then `CollectionCopyModel` or `MapCopyModel` might be what you're looking for. See further down this page for more information.


# Utilities

## `StreamModel`

`StreamModel` is made to manage Wicket models wrapping `Iterable`. A `StreamModel` is a read-only `IModel<Iterable<T>>`.

Use `StreamModel<T> mySteamModel = StreamModel.of(IModel<? extends Iterable<T>> model)` to get started. From there, you can : 
 * Use it as a classic Wicket model : `mySteamModel.getObject()`.
 * Concatenate multiple models : `mySteamModel.concat(IModel<? extends Iterable<? extends T>> firstModel, IModel<? extends Iterable<? extends T>>... otherModels)`.
 * Transform (map) elements of the collection : `mySteamModel.map(Function<T, S> function)`.
 * Get a `IModel` which provides the elements in a specific collection type: `mySteamModel.collect(Supplier<? extends C> supplier)`
 * Combine all of the above : `mySteamModel.concat(IModel<? extends Iterable<? extends T>> firstModel, IModel<? extends Iterable<? extends T>>... otherModels).map(Function<T, S> function).collect(Supplier<? extends C> supplier)`

## `WorkingCopyModel`, `CollectionCopyModel` and `MapCopyModel`

TODO YRO

TODO YRO mention that these models should not be used directly as a more high-level feature is available with the BindableModels (when they'll be implemented in OWSI-Core)