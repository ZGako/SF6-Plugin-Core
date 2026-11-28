# SF6 Plugin Core

A shared core library (`00_SF6PluginCore.dll`) for Street Fighter 6 REFramework.NET C# plugins. It provides common engine integration, lifecycle management, localization, and native in-game UI modification primitives so multiple plugins can share a consistent, conflict-safe foundation.

# Requirements & Installation

- Requires [REFramework](https://github.com/praydog/REFramework) and the C# API (REFramework.NET). Currently, this requires installing a [REFramework-nightly](https://github.com/praydog/REFramework-nightly/releases) build.
- Installed alongside dependent plugins in `reframework/plugins/managed/` (prefixed with `00_` so it loads before consumer plugins).

# Features

- **Native In-Game UI Modification**: Non-destructive modification of SF6's native menus (supporting custom tabs/elements, reordering or removing entries, field overrides, and runtime hooks) with automatic snapshot restoration when unloaded:
  - **Training Pause Menu**: Inject custom tabs, spinners, sliders, submenus, buttons, dividers, custom input guides, and action/input hooks.
  - **Training Shortcut Settings**: Register custom rebindable shortcuts directly in SF6's native Shortcut Settings menu (supporting gamepad, keyboard, and Function modifier bindings) with trigger, hold/update, release, and binding-capture callbacks.
  - **Replay & Replay Takeover Pause Menus**: Add custom controls, reorder entries, and attach decide hooks to both Watch Replay and Replay Takeover pause menus.
  - **Game Options / Settings Menus**: Extend native Options tabs and groups with custom sliders, spinboxes, text entries, and value/disable hooks.
- **Localization & Custom Messages**: Hooks into SF6's native localization system to display custom localized text across all supported game languages, either defined inline or loaded from external JSON translation files (including support for native in-game markup and icon tags).
- **Game Singleton & Plugin Lifecycle Management**: Tracks readiness and teardown lifecycles of key SF6 singletons (e.g., Training Mode, Replay UI, Options, Shortcuts, GUI/Resource managers) and coordinates clean unloading across dependent plugins.
- **Game Flow & Battle HUD Hooks**: Subscribe to SF6 game flow state transitions and Battle HUD lifecycle events (setup, activation, deactivation, and unload).
- **RE Engine & UI Utilities**: Shared helpers for type-checked memory/object access, engine generic collection instantiation, pooled engine strings, GUI hierarchy traversal, asynchronous UI prefab loading, and main-thread frame polling.

