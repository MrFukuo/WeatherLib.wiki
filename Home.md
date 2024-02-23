### WeatherLib (by crocokuo)

***

WeatherLib is a library for the Deltarune fan-game engine Kristal that adds the usage of different types of weather to your mod.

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

`setWeather(types, persist, sfx, parent)`: Sets the weather.

     `types` is either a string (`"rain"`), a table (`{"rain"}` or `{"rain", 1}`), a table of strings (`{"rain", "snow"}`) or a table of tables 
     (`{{"rain", 1}, {"snow", 2}}`). The numbers in the examples set the intensity of the weather. if `types` is nil or some variation of `"none"`, then 
     the weather will reset. If `types` includes `"clear"`, then any overlay a specific weather brings will be gone.
     `persist` is a boolean where if true, the weather will carry between rooms. False by default.
     `sfx` is a boolean where if true, any weather will sound effects (e.g., rain, thunder) will play said effects. True by default.
     `parent` is what the individual particles are added to, by default it uses `getWeatherParent()` which returns either Game.battle or Game.world 
     depending on availability.

`resetWeather()` removes any weather currently in effect.

`keepWeather(keep)`: `keep` is a boolean true by default. If `keep` is false, then any weather will not carry over between rooms.

`hasWeather(type)`: Checks if `type` is a current weather.
     `type` is a string. If `type` is nil, then the function will return true if _any_ type of weather is active, and false if there is no active 
     weather. If `type` is a string, and said string is a valid weather type, then the function will return true if that weather is currently active and 
     false if not.