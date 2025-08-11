# `Dimensions.hpp`: A C++ Dimensional Analysis Framework

This library provides a lightweight, header-only C++ framework for performing compile-time dimensional analysis. It allows you to define a custom system of physical units by specifying a few base scales. The framework then automatically computes the scaling factors for a wide range of derived physical quantities and dimensionless constants.

The library is designed to be extensible and user-friendly, primarily through the use of the **Curiously Recurring Template Pattern (CRTP)** and specialized helper classes.

---

## Core Design: The `Dimensions` Class

The central component is the `Dimensions<Derived_, Real>` class template. It acts as a base class that uses **CRTP** to interface with a concrete, user-defined unit system (`Derived_`).

To create a complete unit system from this base class, you must inherit from `Dimensions` and implement four fundamental scaling functions:

* `constexpr auto LengthScale() const noexcept`
* `constexpr auto DensityScale() const noexcept`
* `constexpr auto TimeScale() const noexcept`
* `constexpr auto TemperatureScale() const noexcept`

From just these four base scales, the `Dimensions` class automatically provides `constexpr` methods to calculate other important scales and dimensionless constants, including:

* **Derived Scales**:
    * `MassScale()`
    * `VelocityScale()`
    * `AccelerationScale()`
    * `ForceScale()`
    * `TractionScale()` (Pressure/Stress)
    * `EnergyScale()`
    * `PotentialScale()`
* **Dimensionless Constants**:
    * `GravitationalConstant()`
    * `BoltzmannConstant()`

---

## Helper Classes for Simpler Usage 🛠️

To simplify the setup for common scenarios, the library provides two intermediate helper classes you can inherit from instead.

### `MechanicalDimensions`

This class is for mechanical systems where temperature isn't a relevant variable. It inherits from `Dimensions` and automatically provides a default `TemperatureScale()` that returns `1.0`, so you don't need to implement it yourself.

### `MechanicalMassDimensions`

This is the **most user-friendly base** for defining mechanical unit systems. It inherits from `MechanicalDimensions` and changes the required interface.

Instead of requiring you to define a `DensityScale`, it allows you to define the more intuitive `MassScale` directly. It then computes the necessary `DensityScale` internally from your `MassScale` and `LengthScale`.

To use this helper, you only need to implement three methods in your final class:

* `LengthScale()`
* `MassScale()`
* `TimeScale()`

---

## Example: Defining an SI Unit System ⚙️

Here's a simple example of how to define a standard SI unit system using the recommended `MechanicalMassDimensions` helper class.

```cpp
#include "Dimensions.hpp"
#include <iostream>

/**
 * @brief A concrete implementation for the International System of Units (SI).
 *
 * Inherits from the user-friendly MechanicalMassDimensions helper,
 * which allows us to define Mass directly instead of Density and sets
 * a default TemperatureScale of 1.0.
 */
class SI_Units final : public Dimensions::MechanicalMassDimensions<SI_Units> {
public:
  // For an SI system, the base scaling factors are all 1.0.
  constexpr auto LengthScale() const noexcept { return 1.0; } // meters (m)
  constexpr auto MassScale() const noexcept { return 1.0; }   // kilograms (kg)
  constexpr auto TimeScale() const noexcept { return 1.0; }     // seconds (s)
};

int main() {
  // Create a constexpr instance of our unit system.
  constexpr SI_Units si;

  // Now, you can get the scaling factors for any derived quantity.
  // For SI units, the force scale is 1.0 (1 kg·m/s² = 1 Newton).
  std::cout << "Force Scale (N): " << si.ForceScale() << std::endl;

  // The energy scale is 1.0 (1 kg·m²/s² = 1 Joule).
  std::cout << "Energy Scale (J): " << si.EnergyScale() << std::endl;

  // This will calculate the dimensionless value of G in the SI system.
  // Because the scales are 1.0, this returns the standard value of G.
  std::cout << "Dimensionless G: " << si.GravitationalConstant() << std::endl;

  return 0;
}


