[(Entity Action Type)](https://origins.readthedocs.io/en/latest/types/entity_action_types/)

Summons a creeper explosion at the position of the entity

## Fields

| Field                | Type                 | Default          | Description                                                           |
|----------------------|----------------------|------------------|-----------------------------------------------------------------------|
| `radius`             | [Float][1]           | `3.0`            | Controls the radius of the explosion                                  |
| `drop_skulls`        | [Boolean][2]         | `false`          | Determines whether mobs should drop their skulls when killed          |
| `create_fire`        | [Boolean][2]         | `false`          | Determines whether the explosion should create fire                   |
| `destruction_type`   | [String][3]          | `"none"`         | Determines if the explosion should destroy the terrain, destroy the terrain and drop the loot of the blocks, or none (`"destroy"`, `"break"` or `"none"` respectively).|

## Examples

```json
{
  "type": "seleni:creeper_boom",
  "drop_skulls": true,
  "radius": 6
}
```

This will create a charged creeper explosion which doesn't destroy blocks or create fire.

## Notes

If you simply want an explosion it's better to use [Explode (Entity Action Type)](https://origins.readthedocs.io/en/latest/types/entity_action_types/explode/)





[1]: https://origins.readthedocs.io/en/latest/types/data_types/float/
[2]: https://origins.readthedocs.io/en/latest/types/data_types/boolean/
[3]: https://origins.readthedocs.io/en/latest/types/data_types/string/