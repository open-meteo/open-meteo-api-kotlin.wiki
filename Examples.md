## Current weather

```kotlin
import com.openmeteo.api.OpenMeteo

val response = OpenMeteo("Amsterdam")
    .currentWeather(TemperatureUnit.Fahrenheit)
    .getOrNull()

response?.run {

    println("Coordinates: [ $latitude, $longitude ]")
    currentWeather?.run {
        println("Timestamp:   $time")
        println("Temperature: $temperature°F")
        println("Message:     $weatherCode")
    }

} ?: println("Error")
```