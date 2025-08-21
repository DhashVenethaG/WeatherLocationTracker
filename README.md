
# WeatherLocationTracker

[![Java](https://img.shields.io/badge/Language-Java-blue)](https://www.java.com/)

WeatherLocationTracker is a simple Java application that retrieves **real-time weather information** 
for any city using the **OpenWeatherMap API**. It displays the weather data in a clean, readable format.

---

## Features
- Fetch current weather for any city worldwide.
- Displays temperature in Celsius.
- Pretty-prints JSON weather data for clarity.
- Beginner-friendly project for learning **API integration in Java**.

---

## Requirements
- Java 8 or above
- org.json library (for JSON parsing)
- Active internet connection
- OpenWeatherMap API key (free signup at [OpenWeatherMap](https://openweathermap.org/api))

---

## How to Run
1. Clone or download the project files.
2. Add your **OpenWeatherMap API key** in `WeatherLocationTracker.java`:

```java
private static final String API_KEY = "YOUR_API_KEY";

3.Compile the Java file with the JSON library:
javac -cp ".;json-20230227.jar" WeatherLocationTracker.java

4.Run the program:
java -cp ".;json-20230227.jar" WeatherLocationTracker

5.Enter the city name when prompted and see the weather details.
