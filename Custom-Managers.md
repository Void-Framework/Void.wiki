# Custom Managers

This page explains how to extend RedstoneFlux by adding custom managers that participate in the energy lifecycle.

## What is a Manager?

A Manager coordinates a domain of responsibility within the energy system. Examples:

* Core energy/network control.
* A specific integration domain (e.g., custom block entities).
* Persistence, analytics, or cross-world coordination.

Managers typically provide:

* Initialization and teardown.
* Per-chunk load/unload operations.
* Periodic update loops.
* Save and cleanup routines.

## Lifecycle

A typical manager participates in these phases:

* `loadNetworks(chunk: Chunk)`: Initialize or hydrate networks/nodes present in a given chunk.
* `startNetworkUpdater()`: Begin periodic update cycles to process energy flow or maintenance.
* `saveNetworks()`: Persist state to storage.
* `cleanUpNetworks()`: Prune stale data and compact or rebuild indices.
* `stopNetworkUpdater()`: Cancel timers and free resources on shutdown.

Aim for idempotent operations and safe handling of chunk/world lifecycle.

## Registering a Custom Manager

To register a custom manager, implement the `Manager<C : BaseComponent<C>>` interface and provide implementations for the required abstract members:

* `createComponent(item: ItemStack): C`
* `isComponent(item: ItemStack): Boolean`
* `createNetwork(uuid: UUID): BaseNetwork<C>`
* `createNetwork(component: C, location: Location): BaseNetwork<C>`
* `loadNetworks(chunk: Chunk)`
* `startNetworkUpdater()`

Then add your manager instance to the energyAPI's manager set, typically in `onEnable()`:

```kotlin
class MyCustomManager(
    override val api: EnergyAPI,
    override val builder: ItemComponentBuilder<MyComponent>
) : Manager<MyComponent> {

    override fun createComponent(item: ItemStack): MyComponent {
        // Construct your custom component from an ItemStack
    }

    override fun isComponent(item: ItemStack): Boolean {
        // Determine if the item represents your component
    }

    override fun createNetwork(uuid: UUID): BaseNetwork<MyComponent> {
        return MyNetwork(api, uuid)
    }

    override fun createNetwork(component: MyComponent, location: Location): BaseNetwork<MyComponent> {
        return MyNetwork(api, component, location)
    }

    override fun loadNetworks(chunk: Chunk) {
        // Load networks from chunk data
    }

    override fun startNetworkUpdater() {
        // Schedule periodic network updates using api.scope
    }
}

// Plugin initialization
val myManager = MyCustomManager(api, myBuilder)
plugin.managers.add(myManager)
```

## Best Practices

* Adhere to thread-safe practices when accessing shared resources.
* Ensure efficient data serialization and deserialization for persistence (consider creating Gson adapters for custom components and networks).
* Test thoroughly under various server conditions and workloads.
* Implement clear logging and debugging mechanisms.
* Keep operations idempotent to handle repeated calls safely.

## Notes

* For network implementations, extend `BaseNetwork<C>` with your own custom network type.
* For component implementations, extend `BaseComponent<C>` to define custom behavior.
* Use `getPersistentData()` from the `Manager` interface to store metadata on ItemStacks.
* For EnergyManagers specifically, see the example in `EnergyManagerImpl` for reference on combining component placement, splitting networks, and using Gson adapters for persistence.
* For serialization into the chunk's PDC, implement your own GSON serialization and deserialization.
