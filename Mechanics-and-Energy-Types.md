# Mechanics and Energy Types

This page describes how to model energy types and define mechanics that produce, store, or consume energy.

## Energy Types

Energy types categorize the form of energy in your ecosystem. Examples:

* `rf`
* `eu`

**Associate an item with an energy type (conceptual):**

```kotlin
class MyComponent : EnergyComponent<MyMechanic>(
    energyType = EnergyTypes.RF,
    mechanic = MyMechanic()
)
```

## Mechanics

Mechanics define behavior for items/blocks interacting with energy networks.

### Registering Mechanics

Mechanics are registered as shown in [Energy Types](#energy-types), when creating your own mechanic you need to override said methods to your own implementation.

**Create your own mechanic (conceptual):**

```kotlin
class MyMechanic : InteractableMechanic, EnergyConverter {

    override fun onRightCLick(e: PlayerInteractEvent?) {
        // Your own logic
    }

    //...
}
```
