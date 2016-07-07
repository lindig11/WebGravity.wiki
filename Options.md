WebGravity - Options
=

Table of Contents
-
+ [About the Zone] (https://eday.inf.ethz.ch/canandre/TiltAndTap/wikis/options#about-the-zone) 
+ [About AccelerationTypes] (https://eday.inf.ethz.ch/canandre/TiltAndTap/wikis/options#about-accelerationtypes) 
+ [Movement Types - General] (https://eday.inf.ethz.ch/canandre/TiltAndTap/wikis/options#movement-types-general) 
+ [Movement Types - Specials] (https://eday.inf.ethz.ch/canandre/TiltAndTap/wikis/options#movement-types-2d-exclusive) 

## About the Zone

In order to know whether to initiate movement, the developer has to specify a **zone**.
The zone is given in **degrees** and a tilt that passes that angle triggers movement. If movement is initiated we say that we are outside the zone, and inside otherwise. Some movements do not have a zone.
In those cases, the slightest offset from the initial position triggers movement.

## About AccelerationTypes

There are four types of acceleration. One is **_static_** and does not care about device acceleration. It is used in **staticAccelerationMove** and it is continuously applied to the velocity for as long as we are outside the zone. The others are taken from device-motion events which we use in **dynamicAccelerationMove**. Their types and are called:
+ [acceleration] (https://developer.mozilla.org/en-US/docs/Web/API/DeviceMotionEvent/acceleration)
+ [accelerationIncludingGravity] (https://developer.mozilla.org/en-US/docs/Web/API/DeviceMotionEvent/accelerationIncludingGravity)
+ [rotationRate] (https://developer.mozilla.org/en-US/docs/Web/API/DeviceMotionEvent/rotationRate)


## Movement Types - General

| **Movement Name**       | **Description**                                                                                                                                                                                                                      | **Zoned** |
|---------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|
| constantSpeed       | Movement does not accelerate. Moves with constant velocity. | Yes |
| staticAcceleration  | Accelerates independently of angle or device acceleration. | Yes |
| dynamicAcceleration | Device Acceleration is continuously added to velocity.  | Yes |
| balanceBoardMove    | The device serves as a board and the movable object is a ball on it. Tilting the device more will make the object move faster. The angle serves as velocity, so technically, the ball does not accelerate. | No |
| mappedContainer     | Each orientation of the device corresponds to a position inside the container. There is a direct mapping of the zone intervals onto the width and height of the container. | No |
| ...| _Wiki under construction_| _-_ |

### MoveType Parameter in 2D  

The **moveType** parameter has the following form in general when used for **two-dimensional** tilting:

```javascript
var moveType = 
    {
        name : 'movementName',
        settings : {
            moveData: { //not needed for mappedContainerMove, balanceBoardMove
               speed: 5,
               acceleration: 0.5 //for staticAccelerationMove
               accelerationType: "acceleration" //for dynamicAccelerationMove
               //alternative values: accelerationIncludingGravity, rotationRate
            },
            zone: { //not needed for balanceBoardMove
                type: 'angles',
                vertical: [-10,10],
                horizontal: [-20,20]
            }
        }
    };
```

## Movement Types - Specials

Here, we show possible initialisations of the **moveType** parameter for _BalanceBoard_ and _MappedContainer_.

### BalanceBoard

Note: Technically, the angle-range is not needed. However, the current framework does not allow to not specify a zone for this movement yet.

```javascript
var moveType = 
    {
        name : 'balanceBoardMove',
        settings : {
            zone: {
                type: 'angles',
                vertical: [-10,10],
                horizontal: [-20,20]
            }
        }
    };
```

### MappedContainer

```javascript
var moveType = 
    {
        name : 'mappedContainerMove',
        settings : {
            zone: {
                type: 'angles',
                vertical: [-15,15],
                horizontal: [-15,15]
            }
        }
    };
```