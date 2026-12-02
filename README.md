# 2D Mega-Racing Simulator 
![GitHub release (latest SemVer)](https://img.shields.io/github/v/release/eteriall/2D-Mega-Racing-Simulator)
![Lines of code](https://img.shields.io/tokei/lines/github/eteriall/2D-Mega-Racing-Simulator) 
![PygameV](https://img.shields.io/badge/pygame-2.0.0-brightgreen)
![Box2dV](https://img.shields.io/badge/Box2d-2.3.10-brightgreen)


Race simulator written in Python 3.8 using pygame and Box2D for physics simulation.
-  [Latest release](https://github.com/eteriall/2D-Mega-Racing-Simulator/releases/download/v1.1/Setup_2D_Mega-Racing_Simulator.exe)
-  [Game screenshots](https://github.com/eteriall/2D-Mega-Racing-Simulator#game-screenshots)
-  [Vehicle modding guide](https://github.com/eteriall/2D-Mega-Racing-Simulator#creating-new-cars)
-  [Level modding guide](https://github.com/eteriall/2D-Mega-Racing-Simulator#creating-new-levels)



## Installation
Want to play? [Download the latest version of the game](https://github.com/eteriall/2D-Mega-Racing-Simulator/releases/download/v1.1/Setup_2D_Mega-Racing_Simulator.exe)!

If you want to modify the __source code__ or simply inspect how it works:

1. Clone this repository to your machine:

    `git clone https://github.com/eteriall/2D-Mega-Racing-Simulator.git`
    
2. Install the required packages:

    `pip install -r requirements.txt`

3. Run the _game.py_ script:

    `python3 game.py`

3. __Enjoy!__

## Modifying vehicles, levels, and game objects
Any beginner programmer can create an extension for our game!
Players can add vehicles and levels. Here is how.
This option is available in both versions, the source version and the
compiled executable.

### Creating new cars
1. Open `/data/cars_settings.json`.
2. This file stores all vehicle parameters in the game. You can also
   modify the parameters of existing cars.
3. To add a completely new car, insert the following structure:
   ```
   "My-car": {
    "price": 0,
    "preview": "previews/my-car-preview.png",
    "parameters": {
      "MAX_FUEL": 100,
      "MAX_CAR_SPEED": 15,
      "MAX_CAR_REVERSE_SPEED": 10,
      "ACCELERATION": 1,
      "ROTATION_SPEED": 1,
      "BRAKES": 3,
      "CAR_WIDTH": 4,
      "CAR_HEIGHT": 1,
      "CAR_FRICTION": 30,
      "BODY_DENSITY": 1,
      "BODY_SPRITE_DELTA": [
        -3,
        0
      ],
      "BODY_SPRITE_SCALE": [
        5,
        2.5
      ],
      "wheels": {
        "left_wheel": {
          "WHEEL_DENSITY": 5,
          "WHEEL_SIZE": 1,
          "WHEEL_POSITION": [
            -3,
            2.4
          ]
        },
        "right_wheel": {
          "WHEEL_DENSITY": 5,
          "WHEEL_SIZE": 1,
          "WHEEL_POSITION": [
            3,
            2.4
          ]
        }
      }
    },
    "sprites": {
      "body": "cars/my-car-body.png",
      "wheel": "wheels/my-car-tire.png"
    },
    "upgrades": {
      "MAX_CAR_SPEED": {
        "start_price": 10000,
        "price_multiplier": 1.5,
        "max_value": 30,
        "levels": 5
      },
      "ACCELERATION": {
        "start_price": 10000,
        "price_multiplier": 1.5,
        "max_value": 5,
        "levels": 3
      },
      "MAX_FUEL": {
        "start_price": 10000,
        "price_multiplier": 1.5,
        "max_value": 300,
        "levels": 5
      },
      "CAR_FRICTION": {
        "start_price": 10000,
        "price_multiplier": 1.5,
        "max_value": 100,
        "levels": 5
      }
    }
   }
    ```

   This structure contains all information about the car: its maximum
   speed, wheel positions, price, and so on.

   Let’s go through the parameters:
   - `my-car` - Replace this with the name of the new vehicle.
   - `price` - The car price.
   - `preview` - Path to the car preview image. The image should be
     806x613px.
   - `parameters` - All car parameters.
     - `MAX_FUEL` - Fuel amount in the car.
     - `MAX_CAR_SPEED` - Maximum car speed.
     - `MAX_CAR_REVERSE_SPEED` - Maximum reverse speed.
     - `ACCELERATION` - Car acceleration.
     - `BRAKES` - Braking power.
     - `ROTATION_SPEED` - Air control / rotation responsiveness.
     - `CAR_WIDTH` - Car body width.
     - `CAR_HEIGHT` - Car body height.
     - `CAR_FRICTION` - Grip level of the car on the road.
     - `BODY_DENSITY` - Body density.
     - `BODY_SPRITE_DELTA` - Offset of the body sprite (in game meters).
     - `BODY_SPRITE_SCALE` - Size of the body sprite (in game meters).
     - `wheels` - All wheels of the vehicle.
       - `left_wheel` or `right_wheel` - built-in wheel names. Replace
         them with names for your new wheels. Wheel names must be unique.
       - `WHEEL_DENSITY` - Wheel density.
       - `WHEEL_SIZE` - Wheel diameter in meters.
       - `WHEEL_POSITION` - Wheel position relative to the car body.
   - `sprites` - Vehicle sprites.
     - `body` - Path to the car body sprite.
     - `wheel` - Path to the wheel sprite.
   - `upgrades` - Upgradable car parameters. There __MUST__ be 4 of them.
     - `MAX_CAR_SPEED` - Replace this with the upgradable parameter. There
       are 7 upgradable parameters in total:
        - `MAX_FUEL`
        - `MAX_CAR_SPEED`
        - `ACCELERATION`
        - `BRAKES`
        - `CAR_FRICTION`
        - `BODY_DENSITY`
        - `ROTATION_SPEED`
     - `start_price` - Initial upgrade price.
     - `price_multiplier` - Final cost multiplier. Upgrade cost is
       calculated as current_level_number * starting_price * final_cost_multiplier.
     - `max_value` - Maximum value of the upgraded parameter. The minimum
       value is specified in the car's own configuration.
     - `levels` - Number of levels.

   By changing the parameters above in the provided structure, you can
   create new cars for the game. If a car does not appear in the car list
   or the game will not start after your changes, check the structure for
   errors and make sure every parameter is correct. If nothing helps,
   [download the file](https://github.com/eteriall/HillClimbRacing/blob/master/source/data/cars_settings.json)
   again.

### Creating new levels
1. Open `/data/levels.json`.
2. This file stores all parameters for all levels in the game. You can
   also modify existing levels.
3. To add a completely new level, insert the following structure:
   ```
   "my-level-name" : {
    "line-color": [255, 255, 255],
    "ground-texture": "ground/terrain_ground.png",
    "bg-texture": "bg/countryside_bg.png",
    "seed": "hills",
    "stage-step": 300,
    "preview": "previews/my-level-preview.png",
    "level-entities-frequency": 5,
    "gravity": -35,
    "max_angle": 30,
    "price": 0,
    "level-entities": {
        "my-entity": {
            "path": "your_object.png",
            "align": "midbottom",
            "delta_y": 10
      }  
    }
   ```
   Replace `my-level-name` with your level name.
   - `line-color` - The "break" line color.
   - `ground-texture` - Path to the ground texture image.
   - `bg-texture` - Path to the background texture image.
   - `seed` - World generation seed.
   - `stage-step` - Distance in meters between checkpoints.
   - `preview` - Path to the level preview image. The image should be
     1093x609px.
   - `level-entities-frequency` - Frequency of background entities. The
     lower the number, the more often the object appears. Minimum value is
     1.
   - `gravity` - Gravity strength.
   - `max_angle` - Maximum terrain "break" angle.
   - `price` - Level price.
   - `level-entities` - Background entities. Optional.
   - - Replace `my-entity` with the tag for your object.
     - `path` - Path to the image for your object.
     - `align` - Anchor point used to place the sprite on the ground.
       Possible values:
       - `midbottom` - Center, bottom side.
       - `bottomleft` - Bottom-left corner.
       - `bottomright` - Bottom-right corner.
       - `delta_y` - Shift of your object along the Y axis.

   By changing the parameters above in the provided structure, you can
   create new levels for the game. If a level does not appear in the game
   after your changes, check the file structure for errors and make sure
   all parameters are correct. If nothing helps,
   [download the file](https://github.com/eteriall/HillClimbRacing/blob/master/source/data/levels.json)
   again.

## Game screenshots
![screenshot0](https://github.com/eteriall/HillClimbRacing/blob/master/source/screenshots/screenshot0.png)

![screenshot](https://github.com/eteriall/2D-Mega-Racing-Simulator/blob/master/source/screenshots/screenshot.png)

![screenshot2](https://github.com/eteriall/HillClimbRacing/blob/master/source/screenshots/screenshot2.png)
