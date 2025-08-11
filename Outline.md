# Outline of the library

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

## Helper Classes for Simpler Usage 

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

## Example: Astronomical Unit System 🪐

Here’s a more advanced example that defines a non-SI unit system. This system is common in astrophysics and uses the **Solar Mass** for mass, the **Astronomical Unit (AU)** for length, and the **Year** for time. This demonstrates how the library computes non-trivial scaling factors.

```cpp
#include "Dimensions.hpp"
#include <iostream>
#include <iomanip>

/**
 * @brief A concrete implementation for an astronomical system of units.
 *
 * This system uses Solar Masses, Astronomical Units (AU), and Years.
 * We provide the scaling factor to convert from our unit back to the
 * base SI unit (e.g., 1 AU = 1.496e11 meters).
 */
class AstroUnits final : public Dimensions::MechanicalMassDimensions<AstroUnits> {
public:
  // The scaling factor for length is 1 AU in meters.
  constexpr auto LengthScale() const noexcept { return 1.495978707e11; }

  // The scaling factor for mass is 1 Solar Mass in kilograms.
  constexpr auto MassScale() const noexcept { return 1.98847e30; }

  // The scaling factor for time is 1 Year in seconds.
  constexpr auto TimeScale() const noexcept { return 3.15576e7; }
};

int main() {
  // Create a constexpr instance of our astronomical unit system.
  constexpr AstroUnits astro;

  // Set precision for cleaner output.
  std::cout << std::fixed << std::setprecision(4);

  // Get the scaling factor for velocity.
  // This value converts a velocity in [AU/Year] to [m/s].
  std::cout << "Velocity Scale (1 AU/Year in m/s): "
            << astro.VelocityScale() << std::endl;

  // Get the scaling factor for energy.
  // This converts energy in [M_sun * (AU/Year)^2] to Joules.
  std::cout << "Energy Scale (to Joules): "
            << std::scientific << astro.EnergyScale() << std::endl;

  // This calculates the dimensionless value of the Gravitational Constant (G)
  // in this specific unit system. In a system of Solar Masses, AU, and Years,
  // G is approximately 4*pi^2.
  std::cout << std::fixed << "Dimensionless G in this system: "
            << astro.GravitationalConstant() << std::endl;

  return 0;
}
```

