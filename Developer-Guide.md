# Developer Guide

Want to contribute or add a new element? Follow these steps.

### Step 1: Register the ID
Open `src/Elements.h` and add your new element to the `ElementType` enum.
```cpp
enum ElementType {
    // ...
    MY_NEW_ELEMENT = 15 // Ensure ID is unique
};
```

### Step 2: Define Properties
Open `src/Elements.cpp` and add the definition to the elements vector.
```
Format: { ID, NAME, COLOR, STATE, BASE_TEMP, CONDUCTIVITY, COOLING_RATE, HIGH_TEMP, HIGH_CONVERT_ID, LOW_TEMP, LOW_CONVERT_ID, FLAMMABILITY }
```

Example:
```
{ MY_NEW_ELEMENT, "URANIUM", GREEN, STATE_POWDER, 22.0f, 0.8f, 0.001f, 2000.0f, LAVA, -999.0f, -1, 0.0f }
```

### Step 3: Build
Rebuild the solution in Visual Studio (Release Mode recommended). The new button will automatically appear in the UI.