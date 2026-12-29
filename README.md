<img src="assets/AppIcons/playstore.png" width="96" alt="Mashtaly logo">

# Mashtaly

A Flutter app that shows you when your plants need water. A sensor in the soil measures moisture, and the app shows the reading next to the local weather and the plant's watering schedule.

<!--
Add three screenshots to a docs/ folder, then move this table out of the comment:

| My plants | Soil moisture | Plant scan |
|:-:|:-:|:-:|
| <img src="docs/plants.png" width="220"> | <img src="docs/moisture.png" width="220"> | <img src="docs/scan.png" width="220"> |
-->

## What it does

- **Soil moisture:** shows the latest reading from the [Mashtaly sensor](https://github.com/s3eedibr/mashtaly_sensor) as a chart, with a refresh button.
- **Plant identification:** take or pick a photo, and Pl@ntNet returns the species. The description comes from Wikipedia.
- **Watering schedule:** set the days, times, and amount for each plant, plus a delay for chosen weather conditions such as rain.
- **Environment check:** compares the local temperature, humidity, cloud cover, and wind with ideal ranges.
- **Community:** post articles, list plants for sale, contact a seller by phone or WhatsApp, and report a post.

## How it fits together

```mermaid
flowchart LR
    Sensor[ESP8266 sensor] -->|soil moisture| RTDB[(Realtime Database)]
    RTDB --> App[Flutter app]
    App <--> FS[(Firestore and Storage)]
    Dash[Web dashboard] <--> FS
    App --> APIs[Pl@ntNet, WeatherAPI, Wikipedia]
```

| Repository | What it is |
|:--|:--|
| **mashtaly_app** | This app |
| [mashtaly_dashboard](https://github.com/s3eedibr/mashtaly_dashboard) | Flutter Web dashboard for admins |
| [mashtaly_sensor](https://github.com/s3eedibr/mashtaly_sensor) | ESP8266 firmware for the soil sensor |

## Built with

Flutter, Cubit (`flutter_bloc`), Firebase (Authentication, Firestore, Realtime Database, Storage, Cloud Messaging), and Syncfusion charts.

```
lib/
  Presentation_Layer/   screens and widgets
  Business_Layer/       cubits for plants, weather, and sensor data
  Data_Layer/           weather models, API, and repository
  Services/             plant scan, weather, Wikipedia, notifications
```

## Run it

You need your own Firebase project, a [Pl@ntNet](https://my.plantnet.org/) API key, and a [WeatherAPI](https://www.weatherapi.com/) key.

```bash
git clone https://github.com/s3eedibr/mashtaly_app.git
cd mashtaly_app
flutterfire configure
flutter pub get
flutter run
```

## Limits

- It needs an internet connection.
- It was designed mainly for indoor plants.
- Pair one sensor at a time, because pairing uses a single shared channel.

## About

Graduation project at The Hashemite University, 2023–2024, built with [Alarbeed87](https://github.com/Alarbeed87). The full [project documentation](https://drive.google.com/file/d/1_7Y2jl7MLyO2ygkfANN9JndZax327qCb/view?usp=sharing) is on Google Drive.
