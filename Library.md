This section describes things that are packaged straight out of the library.

## Types of Weather

The library is packaged with 7 different types of weather; four of those having particles (such as precipitation), and the other three being overlays. This weather includes:

            "rain"
            "thunder"
            "snow"
            "wind" (blows leaves every so often)

            "overcast" (rain overlay)
            "dark_overcast" (thunder overlay)
            "chilly" (snow overlay)

Additionally, "none" is the lack of weather and "clear" is the lack of an overlay.
(pssst try "cd" for a surprise)

## Basic Functions

All functions pertaining to the weather are located in `Game.stage`. Functions to know are the following:

* `setWeather(types, persist, sfx, parent)`: Sets the weather.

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

* `resetWeather()` removes any weather currently in effect.

* `keepWeather(keep)`: `keep` is a boolean true by default. If `keep` is false, then any weather will not carry over between rooms.

* `hasWeather(type)`: Checks if `type` is a current weather.
> `type` is a string. If `type` is nil, then the function will return true if _any_ type of weather is active, and false if there is no active 
> weather. If `type` is a string, and said string is a valid weather type, then the function will return true if that weather is currently active and 
> false if not.

* `getWeathers(item)`: Returns `item`s of all weather currently in effect.
`item` can currently be either `object` (returns the WeatherHandler object) or `type` (returns a string of the weather type).

## Usage

`Game.stage:setWeather(...)` can be called from virtually anywhere. Some recommendations, however, would be:
* `Map:init()` in a `map.lua` file. This is especially useful for map-specific weather (just be sure that `persist` is set to false!).
* During a cutscene, in cases where weather changes on-screen.
* During battle! The WeatherLib works in both World and Battle situations, and in both Light and Dark worlds.

An important thing to take note of is the weather **indoors**. Although it's not a visual thing, there are still things to take note of. For example, you can still hear the rain pattering on the roof when it's raining.
To mimic this effect, the Weatherlib checks if a map has an `inside` boolean property. This can either be set through Tiled's map properties:
![image](https://github.com/MrFukuo/WeatherLib/assets/129907553/2ac8cf6b-9b38-4144-a7b0-b4cfc8cedcf9)
or `Map:init()` in a `map.lua` file (`self.inside = true`).

Additionally, intensity in weather affects multiple factors. These factors are:
* The frequency,
* the amount,
* and the speed.
There is a limit to how high these factors will go, however.