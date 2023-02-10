## Description

Gives the entity (only works on players) a skin overlay based on the texture provided.
_(This is a visual effect only)_

## Fields

| Field                | Type                   | Default                  | Description                                                           |
|----------------------|------------------------|--------------------------|-----------------------------------------------------------------------|
| `texture`            | Texture                | `N/A`                    | Determines the location of the skin overlay texture                   |

## Example

```json
{
    "type":"seleni:skin_overlay",
    "texture":"namespace:textures/overlays/overlay.png",
}
```
(This will overlay the file located at /textures/overlays/overlay.png on the power holder's skin).