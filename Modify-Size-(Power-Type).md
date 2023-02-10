## Description

Modifies the scale of the entity that has this power.

## Fields

| Field                | Type                   | Default                  | Description                                                           |
|----------------------|------------------------|--------------------------|-----------------------------------------------------------------------|
| `scale_types`        | [List of Scale Type][2]| `["seleni:modify_size"]` | Determines which scale types (e.g., width) will be scaled               |
| `scale`              | [Float][1]             | `N/A`                    | Determines how much the scale types will be scaled by                 |


## Example

```json
{
    "type":"seleni:modify_size",
    "scale_types":["seleni:modify_size","pehkui:step_height"],
    "scale":0.5
}
```

(This will make an entity 50% smaller as well as decreasing their step height by the same amount).

[1]: https://origins.readthedocs.io/en/latest/types/data_types/float/
[2]: https://github.com/Virtuoel/Pehkui/wiki/Scale-Types