## Events

Events are at the heart of the functionality provided by Labrador; plugins are booted, exceptions are handled,
and your app is executed based off of triggered events. To fully grok Labrador it is important to know how
Labrador's event system works and how events are triggered.

> These events are those associated with the `Labrador\Engine` interface; an app built on top of Labrador
> may trigger more events than this. If you're implementing an `Engine` it is expected that you trigger
> at *minimum* the following events.

### Overview

Events are triggered using [Evenement](), an extremely simplistic event emitter. Labrador tacks on a couple
additional features to provide some additional functionality.

#### Standardized event listener arguments

All event listeners for Engine events are passed two arguments; a `Labrador\Event\Event` specific to the
event triggered and a `Labrador\Engine` instance that triggered the event. So, all listeners for Engine
triggered events match the following method signature:

```php
<?php

$listener = function(Labrador\Event\Event $event, Labrador\Engine $engine) {
};
```

#### Stopping event propagation

Sometimes it can be useful to stop an event before all listeners have been invoked. By calling
`Labrador\Event\Event::stopPropagation()` you can do exactly that. After calling this method
no additional listeners will be invoked for that event.

### Triggered Events

The following are events triggered by a Labrador\Engine, in order, every time `run()` is executed.

1. `Labrador\Event\PluginBootEvent`

2. `Labrador\Event\AppExecuteEvent`

3. `Labrador\Event\PluginCleanupEvent`

There's a 4th event that could be triggered if an exception is thrown during the invocation
of `Labrador\Engine::run()`:

4. `Labrador\Event\ExceptionThrownEvent`

