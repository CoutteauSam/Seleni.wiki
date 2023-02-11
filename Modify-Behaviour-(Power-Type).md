## Description

Causes entities to lose interest in the power holder.

## Fields

| Field                | Type                   | Default                  | Description                                                              |
|----------------------|------------------------|--------------------------|--------------------------------------------------------------------------|
| `bientity_condition` | [Bientity Condition][1]| N/A                      | Determines conditions in which entitles lose interest in the power holder|


## Example

```json
{
    "type":"seleni:modify_behavior",
    "bientity_condition":{
        "type":"origins:distance",
        "comparison":">",
        "compare_to":5
    }
}
```

(This will make all entities further than 5 blocks lose interest in the power holder).

## Notes
The bientity condition is executed with some entity as the actor and power holder as the target.

[1]: https://origins.readthedocs.io/en/latest/types/meta_condition_types/#bi-entity_conditions