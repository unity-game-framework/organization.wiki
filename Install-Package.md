[< Home](Home)

This guide explains how to install any package from the **UGF** registry.

# Scoped registry

**Unity Package Manager** from the version `2018.3` and above supports the scoped registries.

# Manifest

In order to use packages from the scoped registry, you must to define `scopedRegistries` in the `manifest.json` of the project.

```json
{
  "dependencies": {
    "com.unity.package-manager-ui": "2.0.3",
    "com.unity.modules.ai": "1.0.0",
    "com.unity.modules.animation": "1.0.0"
  },
  "scopedRegistries": [
    {
      "name": "ugf",
      "url": "https://api.bintray.com/npm/unity-game-framework/stable",
      "scopes": [
        "com.ugf"
      ]
    }
  ]
}
```

 - `name`: the name of the registry (must be unique).
 - `url`: the **URL** of the registry, can be `stable` or `dev` (read more about **UGF** registry [here](Registry)).
 - `scopes`: array of the scope names (must contains the `"com.ugf"`).

> Note: using the both registry **stable** and **dev** at the same time not available.

# Install Package

In order to install package to the project, add name and version of package in the `manifest.json` of the project.

Example how to install `com.ugf.test-a` package with version `0.0.0-preview` from the `dev` registry.

> Note: also its available to install from `Unity Package Manager UI`.

```json
{
  "dependencies": {
    "com.ugf.test-a": "0.0.0-preview",
    "com.unity.package-manager-ui": "2.0.3",
    "com.unity.modules.ai": "1.0.0",
    "com.unity.modules.animation": "1.0.0"
  },
  "scopedRegistries": [
    {
      "name": "ugf",
      "url": "https://api.bintray.com/npm/unity-game-framework/dev",
      "scopes": [
        "com.ugf"
      ]
    }
  ]
}
```


