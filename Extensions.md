This section describes things that can be added on as extensions to the WeatherLib

## Custom Weather

Although the library is packaged with 7 different types of weather, it is possible to create your own custom weather types through `CustomWeatherHandler`s.

-- CUSTOM WEATHER TUTORIAL


```lua
local FlippedRain, super = Class("CustomWeatherHandler", "flipped_rain") -- the id ("flipped-rain") MUST be the type of weather defined in lib.json!

function FlippedRain:init(sfx, child, intensity, overlay)

    super.init(self, self.id, sfx, child, intensity, overlay, FlippedRainOverlay(self))
    -- INITIAL STUFF

    if self.sfx then self.weathersounds:play("light_rain", 2, 1) end
    
end

function FlippedRain:onThreshold()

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
            local rain = FlippedRainPiece("world/flippedrain", number, worldx - SCREEN_WIDTH/2, worldy, speedmult * 20, self)
            if self:getRainPieces() < 45 then self.addto:addChild(rain) end -- controls how many pieces can be on the screen at once

        end
    end
end

function FlippedRain:getRainPieces() -- flipped_rain specific function
    local number = 0
    for i, child in ipairs(self.addto.children) do
        if child:includes(FlippedRainPiece) then number = number + 1 end
    end
    return number
end

function FlippedRain:addOverlay()
    local overlay = self.addto:addChild(FlippedRainOverlay(self)) 
    table.insert(Game.stage.overlay, {self, overlay})
    return overlay
end

return FlippedRain
```

Additionally, "none" is the lack of weather and "clear" is the lack of an overlay.
(pssst try "cd" for a surprise)

## Basic Functions

All functions pertaining to the weather are located in `Game.stage`. Functions to know are the following:

`setWeather(types, persist, sfx, parent)`: Sets the weather.

> `types` is either a string (`"rain"`), a table (`{"rain"}` or `{"rain", 1}`), a table of strings (`{"rain", "snow"}`) or a table of tables 
> (`{{"rain", 1}, {"snow", 2}}`). The numbers in the examples set the intensity of the weather. if `types` is nil or some variation of `"none"`, then 
> the weather will reset. If `types` includes `"clear"`, then any overlay a specific weather brings will be gone.
>
> `persist` is a boolean where if true, the weather will carry between rooms. False by default.
>
> `sfx` is a boolean where if true, any weather with sound effects (e.g., rain, thunder) will play said effects. True by default.
>
> `parent` is what the individual particles are added to. By default, it uses `getWeatherParent()` which returns either Game.battle or Game.world 
> depending on availability.

`resetWeather()` removes any weather currently in effect.

`keepWeather(keep)`: `keep` is a boolean true by default. If `keep` is false, then any weather will not carry over between rooms.

`hasWeather(type)`: Checks if `type` is a current weather.
> `type` is a string. If `type` is nil, then the function will return true if _any_ type of weather is active, and false if there is no active 
> weather. If `type` is a string, and said string is a valid weather type, then the function will return true if that weather is currently active and 
> false if not.

## Usage

`Game.stage:setWeather(...)` can be called from virtually anywhere. Some recommendations, however, would be:
* `Map:init()` in a `map.lua` file. This is especially useful for map-specific weather (just be sure that `persist` is set to false!).
* During a cutscene, in cases where weather changes on-screen.
* During battle! The WeatherLib works in both World and Battle situations, and in both Light and Dark worlds.

An important thing to take note of is the weather **indoors**. Although it's not a visual thing, you can still hear the rain pattering on the roof for example.
To mimic this effect, the Weatherlib checks if a map has an `inside` boolean property. This can either be set through Tiled's map properties:
![image](https://github.com/MrFukuo/WeatherLib/assets/129907553/2ac8cf6b-9b38-4144-a7b0-b4cfc8cedcf9)
or `Map:init()` in a `map.lua` file.

Additionally, intensity in weather affects multiple factors. These factors are:
* The frequency,
* the amount,
* and the speed.
There is a limit to how high these factors will go, however.