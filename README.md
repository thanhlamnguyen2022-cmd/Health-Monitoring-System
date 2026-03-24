This project is an IoT-based Health Monitoring System designed to track vital signs in real-time. The system integrates multiple medical sensors with an ESP32 microcontroller to provide accurate data on heart rate, blood oxygen levels, and body temperature.
Hardware Component: ESP32, MAX30102, MLX90614, Buzzer, Push Button.
Technical Detail: The system communicates via the I2C protocol to gather data from the MAX30102 and MLX90614 sensors. The ESP32 processes this raw data and transmits it to a monitoring dashboard for easy visualization.
