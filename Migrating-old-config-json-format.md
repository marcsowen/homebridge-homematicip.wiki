# Migrating the old config.json format

Version 2.8.0 replaces the legacy `devices` object with a `devices` array. The old format is not supported. If a
HomematicIP platform still contains an object-based `devices` value, version 2.8.0 keeps that platform offline and logs
a migration error. It does not modify `config.json` automatically.

Before starting version 2.8.0:

1. Back up `config.json`.
2. Open the JSON configuration editor. Do not save the HomematicIP graphical settings form until the conversion is
   complete because it only understands the new array format.
3. Convert the `devices` value in every HomematicIP platform entry.
4. Restart Homebridge and check that no legacy-configuration error is logged.

For example, convert this legacy configuration:

```json
{
    "platform": "HomematicIP",
    "name": "HomematicIP",
    "access_point": "3014F711A000xxxxxxxxxxxx",
    "auth_token": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    "devices": {
        "HOME_SECURITY_SYSTEM": {
            "hide": true
        },
        "3014F711A000xxxxxxxxxxEF": {
            "openLatch": true,
            "pin": "1234"
        },
        "3014F711A000xxxxxxxxxx22": {
            "hide": true
        }
    }
}
```

to this version 2.8.0 configuration:

```json
{
    "platform": "HomematicIP",
    "name": "HomematicIP",
    "access_point": "3014F711A000xxxxxxxxxxxx",
    "auth_token": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    "hideSecuritySystem": true,
    "devices": [
        {
            "id": "3014F711A000xxxxxxxxxxEF",
            "openLatch": true,
            "pin": "1234"
        },
        {
            "id": "3014F711A000xxxxxxxxxx22",
            "hide": true
        }
    ]
}
```

For each ordinary entry, move its SGTIN from the object key into an `id` property and copy all its options unchanged.
Replace `HOME_SECURITY_SYSTEM: { "hide": true }` with the top-level `hideSecuritySystem: true` option. An empty legacy
`"devices": {}` can be removed entirely or replaced with `"devices": []`.

After migration, per-device entries can be added and edited through **Per-device Options** in the Homebridge UI. See the
[configuration reference](Home) for all available options and their applicable device types.
