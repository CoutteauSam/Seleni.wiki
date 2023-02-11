## Description

Allows end crystals to affect the player and renders a beam pointing to them.

## Fields

| Field                | Type                   | Default                  | Description                                                               |
|----------------------|------------------------|--------------------------|---------------------------------------------------------------------------|
| `bientity_action`    | [Bientity Action][1]   | N/A                      | Determines action which happens when the power holder is near end crystals|


## Example

```json
{
    "type":"seleni:end_crystal",
    "bientity_action":{
        "type":"origins:chance",
        "action":{
            "type":"origins:target_action",
            "action":{
                "type":"origins:heal",
                "amount":1
            }
        },
        "chance":0.025
    }
}
```

(This will cause the entity to slowly heal over time when near end crystals.

[1]: https://origins.readthedocs.io/en/latest/types/meta_action_types/#bientity-actions