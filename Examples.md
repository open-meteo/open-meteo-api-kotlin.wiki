## Current weather

```kotlin
import com.openmeteo.api.OpenMeteo

OpenMeteo("Amsterdam")
    .currentWeather(TemperatureUnit.Fahrenheit)
    .getOrNull()?.run {

        println("+-- $city")
        println("| Coordinates: [ $latitude, $longitude ]")
        currentWeather?.run {
            println("| Timestamp:   $time")
            println("| Temperature: $temperature°F")
            println("| Message:     $weatherCode")
            println("+")
        }

    }
```