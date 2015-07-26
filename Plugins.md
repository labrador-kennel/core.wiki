Plugins provide an easy way to integrate with Labrador's functionality, register
event listeners, share services with the [[Ioc Container|IoC Container]], and
perform bootup activities. Additionally plugins can depend on other plugins;
ensuring that appropriate services are shared.

## Interface Driven Functionality

Plugins are powered by implementing one-or-many finegrained, granular interfaces.
We'll take a look at those interfaces and what functionality you expose by implementing
them.

### `Labrador\Plugin\Plugin`

This is the base interface and identifies a class as being a Labrador plugin. The
only method required to implement is:

```
public function boot() {

}
```

It should perform whatever actions are necessary for that plugin when the `labrador.plugin_boot`
event is called.

### `Labrador\Plugin\EventAwarePlugin`

This plugin extends `Plugin` and requires implementing the following method:

```
public function registerEventListeners(Evenement\EventEmitterInterface $emitter) {

}
```

Obviously, you should register any event listeners that may be required on the
event emitter.

### `Labrador\Plugin\ServiceAwarePlugin`

This plugin extends `Plugin` and requires implementing the following method:

```
public function registerServices(Auryn\Injector) {

}
```

Share, define, alias and do whatever else is required to setup your plugin's
services with the excellent Auryn IoC container.

### `Labrador\Plugin\PluginDependentPlugin`

This plugin extends `Plugin` and requires implementing the following method:

```
public function dependsOn() : array {

}
```

Return an array of `Plugin` type names that this plugin requires to be loaded.
This plugin may not be immediately obvious why it would be used but let's take
a look at an example.

```
<?php

class PdoPlugin implements Labrador\Plugin\ServiceAwarePlugin {

    private $dsn;
    private $user;
    private $password;
    private $options;

    public function __construct(string $dsn, string $user = null, string $password = null, array $options = []) {
        $this->dsn = $dsn;
        $this->user = $user;
        $this->password = $password;
        $this->options = $options;
    }

    public function boot() {
        // noop
    }

    public function registerServices(Auryn\Injector) {
        $injector->share(PDO::class);
        $injector->define(PDO::class, [
            ':dsn' => $this->dsn,
            ':username' => $this->user,
            ':password' => $this->password,
            ':options' => $this->options
        ]);
    }

}

class DatabaseAccessorPlugin implements Labrador\Plugin\ServiceAwarePlugin, Labrador\Plugin\PluginDependentPlugin {

    public function boot() {
        // noop
    }

    public function registerServices(Auryn\Injector) {
        $injector->share('MyClassThatInteractsWithDatabase');
    }

    public function dependsOn : array {
      return [PdoPlugin::class];
    }

}

class MyClassThatInteractsWithDatabase {

    private $pdo;

    public function __construct(PDO $pdo) {
        $this->pdo = $pdo;
    }

}
```

The `PdoPlugin` is very generalized and could be used across many Labrador projects.
The `DatabaseAccessorPlugin` is specific to your application and ensures that a
necessary service is shared with the container. Your class requires that a PDO
object be present in the container; a service that the `PdoPlugin` just so happens
to provide. By returning the name of this plugin in the `dependsOn` array all
plugin related functionality, services registered, event listeners attached, bootup
procedures initiated, and dependencies it may have itself.

For more information check out the next section about the `Labrador\Plugin\PluginManager`.

## PluginManager and You

Plugins by themselves don't actually perform any of the functionality; they just
define what they'd like to do. Something has to actually provide the `Auryn\Injector`
to register services with, handle dependencies, and various other pieces. If you
haven't guessed already we leave that responsibility up to `Labrador\Plugin\PluginManager`.

The `PluginManager` implements an interface, `Labrador\Plugin\Pluggable`, that allows
for the registering, retrieval, and removal of plugins; basically it *manages*
the Plugins for your application. `Labrador\CoreEngine` also implements `Pluggable`
and proxies all of the methods to the `PluginManager`.

The important piece to take away is to let the `PluginManager` handle your plugins.
Either register it through the `Labrador\Engine` powering your application, if the
`Engine` implementation provides the functionality, or on the `PluginManager` in the
IoC container. It provides a lot of tested functionality that powers your plugins
and should definitely be taken advantage of.
