These features are opt-in and not fully finalized. They may change significantly in future versions.

| Feature | How to Enable | What It Does |
|--------|----------------|---------------|
| **Wind Surges** | Set the gamerule:<br>`/gamerule electricityWindSurges true` | Enables storm-based wind simulation. During storms, wind turbines can generate random power surges. Currently, only Electric Lamps react to surges; they receive too much power, enter overdrive, and will eventually burn out. Other blocks do *not* respond to surges yet, because the surge system isn’t exposed in the API for mods to implement custom behaviour. Storms appear and fade dynamically. |