## Principles

The history log machinery is designed to track the action performed on our business entities.

It can also be used to track the differences but this feature should be used with caution as it can be quite time consuming to configure.

## API

```java
historyLogService.log(HistoryEventType.SIGN_IN, HistoryLogObjectsBean.of(user));
```
Actions are defined in `HistoryEventType` which is an enum.

`HistoryLogObjectsBean` is the place where we centralize how the action is transformed into an `HistoryLog` object.

The concrete `HistoryLog` object is defined in the archetype: you can add specific fields to it if needed. It's typically not recommended to randomly use the object1...4 fields.

## Misc

### Renderers/Converters

The history log machinery uses the renderers/converters infrastructure so you need to define either converters (in your Wicket `YourAppApplication` object) or renderers (in `YourAppWebappConfig`).

### Keys for difference display

The keys are built using the following pattern: `history.difference<entity resource key>.<property.path>`. The entity resource key is defined in AbstractHistoryRenderer.