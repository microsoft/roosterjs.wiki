Go back to [Create your own plugin](Create-your-own-plugin)

## Sub topics:

[PluginDomEvent](PluginDomEvent)

[ContentChangedEvent](ContentChangedEvent)

[ExtractContentEvent](ExtractContentEvent)

[BeforePasteEvent](BeforePasteEvent)

## PluginEvent interface

Editor Plugin handles events in onPluginEvent() method. It takes an object which implements PluginEvent interface: 

```typescript
interface PluginEvent {
    eventType: PluginEventType;
    eventDataCache?: { [key: string]: any };
}
```

`eventType` is an enum to tell which type of event it is. It has the following values:

```typescript
const enum PluginEventType {
    KeyDown,
    KeyPress,
    KeyUp,
    CompositionEnd,
    MouseDown,
    MouseUp,
    ContentChanged,
    ExtractContent,
    BeforePaste,
}
```

The first 6 event types are mapped to DOM events. They are triggered when related DOM event happens inside editor. Editor plugin can handle these event by checking the event type, and cast the event object into `PluginDomEvent` in order to get the raw DOM Event object.

The other 3 events are triggered when somewhere calls editor.triggerEvent() API. Each of these event type is mapped to a related PluginEvent interface. For a detailed mapping, please reference to the table below:

| PluginEventType | PluginEvent object interface | DOMEvent       | Trigger                      |
|-----------------|------------------------------|----------------|------------------------------|
| KeyDown         | [PluginDomEvent](PluginDomEvent)               | keydown        | Browser DOM Event            |
| KeyPress        | [PluginDomEvent](PluginDomEvent)               | keypress       | Browser DOM Event            |
| KeyUp           | [PluginDomEvent](PluginDomEvent)               | keyup          | Browser DOM Event            |
| CompositionEnd  | [PluginDomEvent](PluginDomEvent)               | compositionend | Browser DOM Event            |
| MouseDown       | [PluginDomEvent](PluginDomEvent)               | mousedown      | Browser DOM Event            |
| MouseUp         | [PluginDomEvent](PluginDomEvent)               | mouseup        | Browser DOM Event            |
| ContentChanged  | [ContentChangedEvent](ContentChangedEvent)          | -              | setContent, undo, paste, ... |
| ExtractContent  | [ExtractContentEvent](ExtractContentEvent)          | -              | getContent                   |
| BeforePaste     | [BeforePasteEvent](BeforePasteEvent)             | -              | paste                        |


