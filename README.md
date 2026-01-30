# TECHHORIZONS_9.7_SDG-9
IoT-based energy monitoring dashboard for retrofitting factories to perform real-time energy efficiency audits. The system uses low-cost sensors and cloud analytics to track consumption, detect inefficiencies, generate reports, and provide actionable insights through a subscription-based SaaS model for SMEs.
/*
  ESP32 DevKit - SMS Alert using CircuitDigest Cloud
  File: esp32_sms_alert.ino
*/

#include <WiFi.h>               // ESP32 WiFi library
#include <HTTPClient.h>         // HTTP client
#include <WiFiClientSecure.h>   // HTTPS support

// =================== WiFi Credentials ===================
const char* ssid = "CIH_ZONE4_5G";
const char* password = "Cih@2026";

// =================== API Key ===================
const char* apiKey = "cd_pra_300126_7mItXf"; 
// get API key from https://circuitdigest.cloud

// =================== SMS Details ===================
const char* templateID   = "101";
const char* mobileNumber = "919325049997"; // with country code
const char* var1 = "power reached";
const char* var2 = "0.89";

// =======================================================

void setup() {
  Serial.begin(115200);
  delay(1000);

  WiFi.begin(ssid, password);
  Serial.print("Connecting to WiFi");

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("\nWiFi Connected!");
  Serial.print("IP Address: ");
  Serial.println(WiFi.localIP());

  // Send SMS once
  sendSMS();
}

void sendSMS() {
  if (WiFi.status() == WL_CONNECTED) {

    WiFiClientSecure client;
    client.setInsecure();   // Skip SSL certificate check (OK for testing)

    HTTPClient http;

    // API URL
    String apiUrl = "https://www.circuitdigest.cloud/send_sms?ID=" + String(templateID);

    // Begin HTTPS request
    http.begin(client, apiUrl);
    http.addHeader("Authorization", apiKey);
    http.addHeader("Content-Type", "application/json");

    // JSON Payload
    String payload = "{";
    payload += "\"mobiles\":\"" + String(mobileNumber) + "\",";
    payload += "\"var1\":\"" + String(var1) + "\",";
    payload += "\"var2\":\"" + String(var2) + "\"";
    payload += "}";

    // POST request
    int httpResponseCode = http.POST(payload);

    if (httpResponseCode == 200) {
      Serial.println("✅ SMS Sent Successfully!");
      Serial.println(http.getString());
    } else {
      Serial.print("❌ SMS Failed, Error Code: ");
      Serial.println(httpResponseCode);
      Serial.println(http.getString());
    }

    http.end();
  } else {
    Serial.println("⚠ WiFi Not Connected");
  }
}

void loop() {
  // No repeated task
}
