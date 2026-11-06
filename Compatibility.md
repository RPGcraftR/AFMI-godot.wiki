
# Compatibility

 Lists compatibility between **AFMI-Godot** and **Azgaar's Fantasy Map Generator (FMG)** versions, as well as required Godot engine versions.

---

## FMG and Godot versions

| Branch | Supported FMG Versions | Tested Godot Versions |
| :--- | :--- | :--- |
| `FMG-1.153.1` | **1.150.0 — 1.153.1** | **4.7.2** (Compatible with 4.7+)|
| `main` | **1.154.0 — 1.156.0** (latest) | **4.7.2** (Compatible with 4.7+)|

---


## Upon breaking changes from FMG

When an Azgaar's FMG update introduces breaking changes to the data model:

- **`main` Branch**: Updated to support the new FMG data model. Support for older FMG exports will be dropped on this branch.
- **Legacy Branches**: A dedicated branch named after the last supported FMG version (e.g: `FMG-153.1`) is created to preserve support for older exports.

>[!NOTE] Legacy Maintenance
>Legacy branches are unmaintained and will not receive new features. Only bug fixes *may* be ported back.

## Upon breaking changes from Godot

If a Godot update changes `EditorImportPlugin` implementation in a manner that makes past versions incompatible (highly unlikely), the `main` branch will be updated ASAP to support newest stable Godot version.
