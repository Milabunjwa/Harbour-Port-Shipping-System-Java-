# Harbour-Port-Shipping-System-Java-

# ⚓ Harbour Port Shipping System — Java 

## Overview

In this practice assessment, you will design and implement a harbour port management system in Java. The system manages two distinct categories of vessels — **Leisure Vessels** and **Commercial Vessels** — through a shared class hierarchy rooted at `Vessel`.

Your task is to implement all classes described below, demonstrating the four core OOP principles:

| Principle | Where you'll apply it |
|---|---|
| **Encapsulation** | Private fields, controlled getters/setters, immutable fields |
| **Inheritance** | Two-level hierarchy: `Vessel` → `LeisureVessel`/`CommercialVessel` → concrete types |
| **Polymorphism** | `getVesselClass()`, `getDockingFee()` or `getPortTariff()` behave uniquely per type |
| **Abstraction** | `Vessel`, `LeisureVessel`, and `CommercialVessel` are all abstract; concrete types must fulfil the contract |

---

## Class Hierarchy

Vessel  (abstract)
├── LeisureVessel  (abstract)
│   ├── JetSki
│   ├── Yacht
│   └── Ferry
└── CommercialVessel  (abstract)
├── CargoShip
└── OilTanker


---

## Technical Specifications

### 1. Core Classes (`za.co.wethinkcode.model`)

#### `Vessel` (Abstract Base Class)
* **Private Fields**:
    * `registrationNumber` (String) – immutable after construction
    * `captainName` (String) – immutable after construction
    * `hullColor` (String) – mutable
    * `flagState` (String) – mutable
* **Constructor**: Accepts all 4 fields in order.
* **Methods**:
    * Getters for all fields. Setters *only* for `hullColor` (`updateHullColor(String)`) and `flagState` (`updateFlagState(String)`).
    * `getFullId()`: Returns `captainName + " [" + registrationNumber + "]"`
    * `abstract String getVesselClass()`
    * Override `toString()` to include `captainName` and `registrationNumber`.

#### `LeisureVessel` (Abstract Middle Tier)
* **Extends**: `Vessel`
* **Private Fields**: `dockingPermitId` (String, immutable), `active` (boolean, defaults to `true`).
* **Constructor**: Accepts 5 parameters (passes base fields via `super()`, sets `dockingPermitId`).
* **Methods**: Getters for fields, `setActive(boolean)` setter.
* **Abstract Contracts**:
    * `abstract double getDockingFee()`
    * `abstract String getMooringZone()`

#### `CommercialVessel` (Abstract Middle Tier)
* **Extends**: `Vessel`
* **Private Fields**: `chartererId` (String, immutable), `cargoCapacityTons` (int, mutable).
* **Constructor**: Accepts 6 parameters. Throws an `IllegalArgumentException` if `cargoCapacityTons` is less than 10.
* **Methods**: Getters, `updateCargoCapacity(int)` (must also validate against the minimum threshold).
* **Abstract Contracts**:
    * `abstract double getPortTariff()`
    * `abstract String getCargoCategory()`

---

### 2. Concrete Subclasses

#### `JetSki`
* Extends `LeisureVessel`. Constant fee `R150.00`.
* `getMooringZone()` returns `"Jetty Launch Area Only"`.
* `getVesselClass()` returns `"Personal Watercraft"`.

#### `Yacht`
* Extends `LeisureVessel`. Constant fee `R750.00`.
* Has a private boolean field `isCharterLicensed`. Includes a getter and `applyCharterLicense(boolean)`.
* `getMooringZone()` returns `"Marina Slipways"`.
* `getVesselClass()` returns `"Luxury Yacht"`.

#### `Ferry`
* Extends `LeisureVessel`. Constant fee `R1200.00`.
* Has a private String field `operatorCompany`.
* `getMooringZone()` returns `"Passenger Terminal Pier"`.
* `getVesselClass()` returns `"Commercial Passenger Ferry"`.

#### `CargoShip`
* Extends `CommercialVessel`.
* Has a mutable String field `freightType` and an immutable String field `imoNumber`.
* `getPortTariff()` computes: `BASE_TARIFF (R5000.00) + (cargoCapacityTons * R25.00)`.
* `getCargoCategory()` returns `"Dry and Containerised Bulk"`.
* `getVesselClass()` returns `"Cargo Carrier (" + freightType + ")"`.

#### `OilTanker`
* Extends `CommercialVessel`. Constant tariff `R25000.00` regardless of weight.
* Has a mutable String field `assignedTerminal`.
* `getCargoCategory()` returns `"Hazardous Liquid Petroleum"`.
* `getVesselClass()` returns `"Tanker (" + assignedTerminal + ")"`.

---

### 3. Service Layer (`za.co.wethinkcode.service`)

#### `PortTerminal`
* **Fields**: `terminalName` (String), `leisureVessels` (List of `LeisureVessel`), `commercialVessels` (List of `CommercialVessel`).
* **Methods**:
    * `addLeisureVessel(LeisureVessel)`
    * `addCommercialVessel(CommercialVessel)`
    * `getTotalDockingRevenue()`: Sums docking fees of **active** leisure vessels.
    * `getTotalCommercialTariffRevenue()`: Sums port tariffs of all commercial vessels.
    * `printAllVesselClasses()`: Iterates through both lists and prints out the return value of `getVesselClass()` to standard output.

---

## Theory & Reflection Questions

### Question 1 — Polymorphism vs. Static Typing 
Your `PortTerminal` processes all `LeisureVessel` instances inside a loop. Explain how the Java Runtime Environment determines which implementation of `getDockingFee()` to call at runtime, given that the list holds a mix of `JetSki`, `Yacht`, and `Ferry` items. Contrast this with compile-time binding.

### Question 2 — Input Validation and Exception Design 
In `CommercialVessel`, we throw an `IllegalArgumentException` if the `cargoCapacityTons` drops below 10. Why is it structurally superior to perform this validation inside the object's constructor/setters rather than validating user input inside `Main.java` before calling the constructor?

### Question 3 — Testing Strategy: Edge Cases and Refactoring 
A classmate writes tests for `PortTerminal` but only tests `getTotalDockingRevenue()` with an empty collection. Explain why this approach fails to confirm code correctness. Give two examples of logical bugs that a test containing mixed active/inactive vessels would catch but an empty test wouldn't.