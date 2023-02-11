## Description

Allows end crystals to grant boosts to a player within range as well as rendering a beam towards them.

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

## Notes
The bientity action is executed with the end crystal as the actor and power holder as the target when the crystal is "powering" the power holder.

[1]: https://origins.readthedocs.io/en/latest/types/meta_action_types/#bientity-actions