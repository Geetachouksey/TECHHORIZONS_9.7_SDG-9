# TECHHORIZONS_9.7_SDG-9
IoT-based energy monitoring dashboard for retrofitting factories to perform real-time energy efficiency audits. The system uses low-cost sensors and cloud analytics to track consumption, detect inefficiencies, generate reports, and provide actionable insights through a subscription-based SaaS model for SMEs.
# ESP32 SMS Alert using CircuitDigest Cloud

This project demonstrates how to send SMS alerts using an ESP32 DevKit through the CircuitDigest Cloud API. The ESP32 connects to Wi-Fi and sends an HTTPS POST request to trigger an SMS alert when a specific condition (such as a power threshold) is met.

## Features
- ESP32 Wi-Fi connectivity
- SMS alerts via CircuitDigest Cloud
- HTTPS API communication
- JSON-based payload
- Suitable for IoT and energy monitoring applications

## Hardware Required
- ESP32 DevKit
- Wi-Fi network

## Libraries Used
- WiFi.h
- HTTPClient.h
- WiFiClientSecure.h

## Configuration
Update the following parameters in the code:
- Wi-Fi SSID and Password
- CircuitDigest API Key
- SMS Template ID
- Mobile Number (with country code)
- Message variables (var1, var2)

## How It Works
1. ESP32 connects to the configured Wi-Fi network
2. An HTTPS request is created using CircuitDigest Cloud API
3. JSON payload is sent with message parameters
4. SMS alert is delivered to the registered mobile number

## Use Cases
- Energy threshold alerts
- Industrial monitoring
- Smart factory notifications
- IoT-based warning systems

## Security Note
The project uses `client.setInsecure()` to bypass SSL verification. This is recommended only for testing purposes, not for production environments.

## API Reference
CircuitDigest Cloud  
https://circuitdigest.cloud

## Author
Geeta Jitendra Chouksey  
Industrial Internet of Things (IIoT)
