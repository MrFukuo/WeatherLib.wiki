This section describes things that can be added on as extensions to the WeatherLib.

## Custom Weather Handler

Although the library is packaged with 7 different types of weather, it is possible to create your own custom weather types. For this example, we'll be re-creating `rain` (specifically the rain showcased in the Deltarune 9/2022 Status Update).

1) First and foremost, you'll want to edit the `lib.json` file to extend the list of possible weathers. the "config" table would look something like this:
```lua
    "config": {
        "extraWeathers": [
            "example"
        ]
    }
```

***

2) Next, create a `.lua` file in `scripts/objects/weather`. The file path is an important part of the process, so make sure it's accurate.
An example is shown below.

```lua
local Example, super = Class("CustomWeatherHandler", "example") -- the id ("example") MUST be the type of weather defined in lib.json!

return Example
```

***

3) Initialize the handler. This is explained in more depth in the [Library](https://github.com/MrFukuo/WeatherLib/wiki/Library) section, however;
* `sfx` is a boolean,
* `parent` is (most commonly) `Game.world` or `Game.battle`,
* `intensity` is a number,
* and `overlay` is a boolean.

These variables correspond with;
* `self.sfx`,
* `self.addto`,
* `self.intensity`,
* and `self.haveoverlay`.

`self.thres` is a range of values that affects the frequency of weather. For example, "every `math.random(thres[1], thres[2])`, 'abc' will happen.", with "abc" being function `onThreshold()`, which will be mentioned right after this.

As for the `super.init()` line, `self.id` is not important for the topic, and `ExampleOverlay(self)` will be touched on later.

```lua
local Example, super = Class("CustomWeatherHandler", "example") -- the id ("example") MUST be the type of weather defined in lib.json!

function Example:init(sfx, parent, intensity, overlay)

    super.init(self, self.id, sfx, parent, intensity, overlay, ExampleOverlay(self))

    self.thres = {1, 6}
    if self.sfx then self.weathersounds:play("light_rain", 2, 1) end
    
end

return Example
```

***

4) Finally, now that the custom handler is initialized, we need to tell it to actually _do_ something. This will be done through `onThreshold()`, which runs every time `self.timer`, which is decreased by 1 every frame, is reduced to 0 (self.timer is that `math.random(thres[1], thres[2])` thing from before!).

All the code below does is pick a sprite, then add `ExamplePiece`s (see [Custom Weather Pieces](https://github.com/MrFukuo/WeatherLib/wiki/Extensions#custom-weather-pieces) section) at 6 (basically) evenly spaced points above the screen, to ensure a wide spread of rain. This process is repeated as many times as what your `intensity` is  set to.

```lua
function Example:onThreshold()

    local amount = self.intensity

    local speedmult = self.intensity

    for _ = amount, 1, -1 do

        for i = 6, 1, -1 do

            local a = 0.25 * (i - 1)
            local b = 0.25 * i

            local number = Utils.pick({"three", "five", "six", "nine", "nine_alt"})
            local x = math.random(SCREEN_WIDTH * a, SCREEN_WIDTH * b)
            local y = math.random(0, 40)
            local worldx, worldy = self:getRelativePos(x, 0 - y, self.addto)
            local piece = ExamplePiece("world/example", number, worldx, worldy, speedmult * 20, self)
            if self:getPieceAmount(piece) <= 45 then self:addPiece(piece) end

        end
    end
end
```

After all is said and done, your file should look something like this:

```lua

local Example, super = Class("CustomWeatherHandler", "example") -- the id ("example") MUST be the type of weather defined in lib.json!

function Example:init(sfx, parent, intensity, overlay)

    super.init(self, self.id, sfx, parent, intensity, overlay, FlippedRainOverlay(self))

    self.thres = {1, 6}
    if self.sfx then self.weathersounds:play("light_rain", 2, 1) end
    
end

function Example:onThreshold()

    local amount = self.intensity

    local speedmult = self.intensity

    for _ = amount, 1, -1 do

        for i = 6, 1, -1 do

            local a = 0.25 * (i - 1)
            local b = 0.25 * i

            local number = Utils.pick({"three", "five", "six", "nine", "nine_alt"})
            local x = math.random(SCREEN_WIDTH * a, SCREEN_WIDTH * b)
            local y = math.random(0, 40)
            local worldx, worldy = self:getRelativePos(x, 0 - y, self.addto)
            local piece = ExamplePiece("world/example", number, worldx, worldy, speedmult * 20, self)
            if self:getPieceAmount(piece) < 45 then self:addPiece(piece) end
        end
    end
end

return Example
```

***

Great! You've set up your custom Handler. That's only a third of the way, though.

## Custom Weather Pieces

The process for setting up the Pieces is similar (as all objects -- Handlers, Pieces and Overlays -- are derived from the Object Class).

***

1) First, create a `.lua` file in `scripts/objects`, where the super is `"WeatherPiece"`.

```lua
local ExamplePiece, super = Class("WeatherPiece")

return ExamplePiece
```

***

2) Initialize the Piece.
* `blend_mode` is the blend mode that the piece will be drawn with,
* `alpha` is self-explanatory,
* and `offscreen_sides` is a table of the sides of the screen where the weather piece is considered "offscreen".

`self.thres` is a range of values that affects the frequency of weather. For example, "every `math.random(thres[1], thres[2])`, 'abc' will happen.", with "abc" being function `onThreshold()`, which will be mentioned right after this.

As for the `super.init()` line, `self.id` is not important for the topic, and `ExampleOverlay(self)` will be touched on later.

```lua
function ExamplePiece:init(path, sprite, x, y, speed, handler)
    super.init(self, path, sprite, x, y, speed, handler)
    --super:init()

    self.sprite = Sprite(path.."/"..sprite)
    self.sprite:setScale(2)
    self.sprite.inherit_color = true

    self:setPosition(self.x, self.y - (self.sprite.height * 2))
    
    self.blend_mode = "add"
    self.alpha = 0.4

    self.offscreen_sides = {"bottom", "left"} -- the sides of the screen where the weather piece is considered "offscreen"
end
```

***

3) Finally, now that the custom piece is initialized, we'll need to tell it how to behave. It's rain

```lua
function ExamplePiece:handleMovement()
    self.x, self.y = self.x + self.speed * 0.5 * DTMULT, self.y + self.speed * DTMULT

    if self.y - self.inity > (Game.world.map.height * Game.world.map.tile_height) + 120 then
        Utils.approach(self.alpha, 0, DTMULT)
        if self.alpha < 0.5 then self:remove() end
    end
end

function FlippedRainPiece:onOffscreen()
    self:remove()
end
```

Okay thats it thats all you  get figure the rest out yourself. #:<