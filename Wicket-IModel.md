# StreamModel

`StreamModel` is made to manage Wicket models wrapping `Iterable`. A `StreamModel` is a read-only `IModel<Iterable<T>>`.

Use `StreamModel<T> mySteamModel = StreamModel.of(IModel<? extends Iterable<T>> model)` to get started. From there, you can : 
 * Use it as a classic Wicket model : `mySteamModel.getObject()`.
 * Concatenate multiple models : `mySteamModel.concat(IModel<? extends Iterable<? extends T>> firstModel, IModel<? extends Iterable<? extends T>>... otherModels)`.
 * Transform (map) elements of the collection : `mySteamModel.map(Function<T, S> function)`.
 * Get a `IModel` wrapping a specific collection : `mySteamModel.collect(Supplier<? extends C> supplier)`
 * Combine multiple features : `mySteamModel.concat(IModel<? extends Iterable<? extends T>> firstModel, IModel<? extends Iterable<? extends T>>... otherModels).map(Function<T, S> function).collect(Supplier<? extends C> supplier)`