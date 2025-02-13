## Ship Structure

### Overview
The ship model is located at the following path in the scene hierarchy:

`Environment/HangarShip/ShipInside/DecapitatedShip`


### Accessing the Ship Model
You can retrieve the `DecapitatedShip` GameObject using one of the following methods:

```csharp
// Using GameObject.Find (Not recommended)
var ship = GameObject.Find("Environment/HangarShip/ShipInside/DecapitatedShip");

// Using Game's references
var ship = StartOfRound.Instance.shipAnimator.transform.Find("ShipInside/DecapitatedShip");

// Using ShipWindows API
var ship = ShipWindows.windowManager.decapitatedShip;
```

### Ship Components

The DecapitatedShip GameObject acts as a container for six primary ship parts:
| Part       | GameObject  |
| ---------- | ----------  |
| Roof       | `Roof`      |
| Floor      | `Floor`     |
| Door       | `Door`      |
| Left Wall  | `SideLeft`  |
| Right Wall | `SideRight` |
| Back Wall  | `SideBack`  |