🧤 Smart Glove for Sign Language Translation

An IoT-based system that translates hand gestures into text and speech to help deaf and mute people communicate easily, especially in hospitals and medical environments.

⸻

📌 Project Idea

Communication with deaf and mute patients can be difficult in hospitals.
This project introduces a smart glove that detects hand gestures and converts them into readable text and audible speech through a mobile application.

⸻

🎯 Features

* Detects hand gestures using sensors
* Sends gesture data via Bluetooth
* Converts gestures to text in real time
* Plays speech output for better communication
* Uses cloud database for gesture mapping

⸻

🏗️ System Architecture

The system consists of three main parts:

1️⃣ Smart Glove (Hardware)

Collects hand movement data using sensors.

Components used:

* ESP32 Microcontroller
* Flex Sensors
* MPU6050 Motion Sensor
* Bluetooth Communication

⸻

2️⃣ Mobile Application (Flutter)

Receives gesture codes from ESP32 and matches them with a cloud database.

Main functionalities:

* Bluetooth connection with ESP32
* Firebase Realtime Database integration
* Real-time UI updates
* Speech output generation

⸻

3️⃣ Cloud Database

Stores gesture codes and their corresponding phrases.

Technology used:
Firebase Realtime Database

⸻

💻 Technologies Used

* Flutter (Dart)
* Firebase Realtime Database
* ESP32 & Arduino
* Bluetooth Communication
* Sensors (Flex Sensors, MPU6050)

⸻

🚀 How It Works

1. User performs a hand gesture using the smart glove.
2. Sensors capture finger bending and hand motion.
3. ESP32 sends gesture code via Bluetooth.
4. Flutter app receives the code.
5. App searches Firebase for the matching phrase.
6. Phrase is displayed and spoken aloud.

⸻

🎥 Future Improvements

* Add more gesture vocabulary
* Add multiple languages support
* Improve gesture recognition accuracy
* Integrate machine learning for smarter recognition

⸻

👩‍💻 Author

Dina Waleed Fayez Abed
Computer Systems Engineering Graduate
