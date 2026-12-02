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

# Creating a Plugin with SF6 Plugin Core

## Project Setup (`.csproj`)

Target `net10.0` (matching Core) and reference `REFramework.NET.dll` along with the generated bindings from `reframework/plugins/`.

Add `SF6-Plugin-Core` to your repository (for example as a git submodule at `Core/`) and add a `ProjectReference` with `<Private>False</Private>` and `<ExcludeAssets>runtime</ExcludeAssets>` so your plugin compiles against Core without copying a duplicate `00_SF6PluginCore.dll` into its output:

```xml
<ItemGroup>
    <ProjectReference Include="../Core/SF6PluginCore.csproj">
        <Private>False</Private>
        <ExcludeAssets>runtime</ExcludeAssets>
    </ProjectReference>
</ItemGroup>
```

## Plugin Entry/Exit & Core Assembly Resolution

REFramework.NET loads each managed plugin into its own `AssemblyLoadContext`. Because `00_SF6PluginCore.dll` loads first (due to the `00_` filename prefix), consumer plugins hook `AssemblyLoadContext.Resolving` to bind to the already-loaded Core assembly and verify that the loaded Core `Major` and `Minor` version satisfies what the plugin was built against.

Mark `InitializePlugin` and `UnloadPlugin` with `[MethodImpl(MethodImplOptions.NoInlining)]` so the JIT does not try to resolve `SF6_Plugin_Core` types before `Resolving` is attached in `PluginEntryPoint`:

```csharp
using System.Reflection;
using System.Runtime.CompilerServices;
using System.Runtime.Loader;
using REFrameworkNET;
using REFrameworkNET.Attributes;
using SF6_Plugin_Core;
using SF6_Plugin_Core.Services;

namespace MySF6Plugin;

public static class MyPlugin
{
    private static bool _isInitialized;
    private static int _isUnloaded;

    [MethodImpl(MethodImplOptions.NoInlining)]
    private static void InitializePlugin()
    {
        _isInitialized = true;
        API.LogInfo("Loading MySF6Plugin...");

        CoreLifecycle.OnCoreUnloading += PluginExitPoint;
        GameSingletonManager.RegisterOptionManager(OnOptionsReady, OnOptionsUnload);
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    private static void UnloadPlugin()
    {
        _isInitialized = false;
        CoreLifecycle.OnCoreUnloading -= PluginExitPoint;
        GameSingletonManager.UnregisterOptionManager(OnOptionsReady, OnOptionsUnload);

        OnOptionsUnload();
    }

    private static void OnOptionsReady()
    {
        // Register UI modifications, hooks, etc.
    }

    private static void OnOptionsUnload()
    {
        // Unregister UI modifications and clean up state
    }

    [PluginEntryPoint]
    public static void PluginEntryPoint()
    {
        _isInitialized = false;
        Volatile.Write(ref _isUnloaded, 0);

        var currentALC = AssemblyLoadContext.GetLoadContext(Assembly.GetExecutingAssembly());
        if (currentALC == null)
        {
            API.LogError("Failed to get the current AssemblyLoadContext. Plugin initialization aborted.");
            return;
        }

        currentALC.Resolving += OnResolvingCore;

        try
        {
            InitializePlugin();
        }
        catch (Exception ex)
        {
            API.LogError($"[MySF6Plugin] Failed to initialize plugin: {ex.Message}");
            currentALC.Resolving -= OnResolvingCore;
        }
    }

    [PluginExitPoint]
    public static void PluginExitPoint()
    {
        if (Interlocked.Exchange(ref _isUnloaded, 1) == 1) return;

        if (_isInitialized)
            try
            {
                UnloadPlugin();
            }
            catch (Exception ex)
            {
                API.LogError($"Exception during PluginExitPoint: {ex}");
            }

        try
        {
            var currentALC = AssemblyLoadContext.GetLoadContext(Assembly.GetExecutingAssembly());
            currentALC?.Resolving -= OnResolvingCore;
        }
        catch (Exception ex)
        {
            API.LogError($"Exception during AssemblyLoadContext cleanup: {ex}");
        }
    }

    private static Assembly? OnResolvingCore(AssemblyLoadContext context, AssemblyName assemblyName)
    {
        if (assemblyName.Name == "00_SF6PluginCore")
            foreach (var alc in AssemblyLoadContext.All)
                foreach (var loadedAssembly in alc.Assemblies)
                    if (loadedAssembly.GetName().Name == "00_SF6PluginCore")
                    {
                        var required = assemblyName.Version;
                        var loaded = loadedAssembly.GetName().Version;
                        if (required != null && loaded != null &&
                            (loaded.Major != required.Major || loaded.Minor < required.Minor))
                        {
                            API.LogError(
                                $"[MySF6Plugin] Incompatible 00_SF6PluginCore version: requires {required.Major}.{required.Minor}+ (same major version), found {loaded.Major}.{loaded.Minor}.{loaded.Build}. Please update SF6 Plugin Core.");
                            return null;
                        }

                        return loadedAssembly;
                    }

        API.LogError(
            $"Failed to resolve assembly: {assemblyName.Name}. Ensure that 00_SF6PluginCore is loaded and accessible.");
        return null;
    }
}
```

## Working Examples

For full examples of UI injection (`PauseMenuManager`, `OptionsSettingsManager`, `ReplayPauseMenuManager`, `ShortcutManager`), localization (`LocalizationManager` and `CustomMessage`), and hooks (`BFlowHooks`, `BattleHudHooks`), see:
- [SF6 Training Mode Plus](https://github.com/ZGako/SF6-Training-Mode-Plus)
- [SF6 Expanded Settings](https://github.com/ZGako/SF6-Expanded-Settings)

