[(Entity Action Type)](https://origins.readthedocs.io/en/latest/types/entity_action_types/)

Summons an area effect cloud and copies the status effects from the source entity to it.

## Fields

| Field                | Type                 | Default          | Description                                                           |
|----------------------|----------------------|------------------|-----------------------------------------------------------------------|
| `remove_own_effect`  | [Boolean][2]         | `false`          | Determines whether the source entity keeps their effects afterwards   |
| `radius`             | [Float][1]           | `2.5`            | Determines the starting radius of the area effect cloud               |
| `radius_on_use`      | [Float][1]           | `-0.5`           | Determines how much the radius changes after an entity uses it        |


## Examples

```json
{
  "type": "seleni:area_effect_from_active_status_effects",
  "radius": 10.0,
  "radius_on_use": -1.0
}
```

This will spawn an area effect cloud with radius 10 which shrinks by 1 block every use.




[1]: https://origins.readthedocs.io/en/latest/types/data_types/float/
[2]: https://origins.readthedocs.io/en/latest/types/data_types/boolean/
[3]: https://origins.readthedocs.io/en/latest/types/data_types/string/