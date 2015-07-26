Events are at the heart of the functionality provided by Labrador; plugins are booted, exceptions are handled,
and your app is executed based off of triggered events. To fully grok Labrador it is important to know how
Labrador's event system works and how events are triggered.

> These events are those associated with the `Labrador\Engine` interface; an app built on top of Labrador
> may trigger more events than this. If you're implementing an `Engine` it is expected that you trigger
> at *minimum* the following events.

### Overview

Events are triggered using [Evenement](https://github.com/igorw/evenement), an extremely simplistic event emitter. Labrador tacks on a couple
additional features to provide some additional functionality.

#### Standardized event listener arguments

All event listeners for Engine events are passed two arguments; a `Labrador\Event\Event` specific to the
event triggered and a `Labrador\Engine` instance that triggered the event. So, all listeners for Engine
triggered events match the following method signature:

```php
<?php

$listener = function(Labrador\Event\Event $event, Labrador\Engine $engine) {};
```

The specific type of `Labrador\Event\Event` object passed for each event is detailed below.

#### Stopping event propagation

Sometimes it can be useful to stop an event before all listeners have been invoked. By calling
`Labrador\Event\Event::stopPropagation()` you can do exactly that. After calling this method
no additional listeners will be invoked for that event.

### Triggered Events

The following are events triggered by a Labrador\Engine, in order, every time `run()` is executed.

#### labrador.environment_initialize
Event Type: `Labrador\Event\EnvironmentInitializeEvent`

An event triggered before any plugins are booted or non-Labrador services added to the container.
This event gives you an opportunity to perform environment specific actions or validations
that the environment is sufficient for your application.

#### labrador.plugin_boot
Event Type: `Labrador\Event\PluginBootEvent`

An event that gives plugins an opportunity to register event listeners, wire up services, and perform
any other startup task the plugin may require.

#### labrador.application_execute
Event Type: `Labrador\Event\AppExecuteEvent`

An event triggered when Labrador is finished starting up and booting all plugins. Your
application's logic should kick in at this point.

#### labrador.plugin_cleanup
Event Type: `Labrador\Event\PluginCleanupEvent`

An event triggered after the application has finished executing. This gives your application
and plugins an opporutnity to perform any cleanup tasks that should happen at the end of a
request. This event will trigger even if an exception is thrown.

#### labrador.exception_thrown
Event Type: `Labrador\Event\ExceptionThrownEvent`

This event is not guaranteed to be triggered on every request. It is only triggered if an
exception is thrown at any point during the processing of `Labrador\Engine::run()`.

