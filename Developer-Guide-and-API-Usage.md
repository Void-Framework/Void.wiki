# Developer Guide and API Usage

This page explains how to depend on RedstoneFlux and interact with its services programmatically.

## Dependency Setup (JitPack)

### Gradle (Kotlin DSL)

```kotlin
pluginManagement {
    repositories {
        gradlePluginPortal()
        maven("https://jitpack.io")
    }
}

repositories {
    maven("https://jitpack.io")
}

dependencies {
    implementation("com.github.Jadiefication:RedstoneFlux:VERSION")
}
```

### Maven

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.Jadiefication</groupId>
        <artifactId>RedstoneFlux</artifactId>
        <version>VERSION</version>
    </dependency>
</dependencies>
```

---

## Accessing Services

RedstoneFlux exposes services via the platform service registry. Obtain the provider at runtime.

### Kotlin

```kotlin
val services = server.servicesManager
val energyApi = services.getRegistration(EnergyAPI::class.java)?.provider
    ?: error("EnergyAPI not available (is RedstoneFlux installed and enabled?)")

val energyManager = services.getRegistration(EnergyManager::class.java)?.provider
    ?: error("EnergyManager not available")
```

### Java

```java
ServicesManager services = getServer().getServicesManager();

RegisteredServiceProvider<EnergyAPI> apiProvider = services.getRegistration(EnergyAPI.class);
if (apiProvider == null) throw new IllegalStateException("EnergyAPI not available");
EnergyAPI energyApi = apiProvider.getProvider();

RegisteredServiceProvider<EnergyManager> mgrProvider = services.getRegistration(EnergyManager.class);
if (mgrProvider == null) throw new IllegalStateException("EnergyManager not available");
EnergyManager energyManager = mgrProvider.getProvider();
```

---

## Working With Networks

**Concepts:**

* Networks connect producers, buffers, and consumers.
* They are chunk-aware and updated on a scheduler, with periodic persistence.

**Typical operations:**

* Find or inspect a network (e.g., by location or identifier).
* Register/unregister nodes your plugin provides.
* Trigger or align with maintenance windows when performing bulk changes.

**Example (conceptual):**

```kotlin
val location = player.location
val network = energyManager.networks.firstOrNull { it.contains(location) }  // Conceptual lookup

if (network != null) {
    logger.info("Network ${network.id}")
}
```

---

## Items, Energy Types, and Mechanics

Items can carry metadata that defines:

* Energy type (e.g., `"rf"`, `"eu"`).
* Mechanic identifiers (e.g., generators, batteries, consumers) used by your plugin.

**Conceptual usage:**

```kotlin
val item = player.inventory.itemInMainHand

// Example: Get the energy type.
val type = energyManager.getEnergyType(item)
```
