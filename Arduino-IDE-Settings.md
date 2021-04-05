## Intro
- We are using 2 different arduino compatible boards:
  - AZDelivery new NodeMCU V3 (is old, but that's the name)
    - ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTJpHVtoo0jzC1F9uBSuOkEGHWA-S-ZaIH3YYsS44M6a7tGWXFzyIGMOWAOyD4co9V07ps_ayw&usqp=CAc)
  - D1 Mini
    - ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTiC9qMHvQSbz9qi5tIEB3k_4P5oG1fSFtRzotrZfSUtBBKAV9d3G-ccS2Ot1dXgsZJLM_DcH0&usqp=CAc)
- Both are based on a wifi chipset **esp8266**
- Both are compatible with NodeMCU v1 in the Arduino IDE Board settings
- Both transmit through the serial monitor with a frequency of 115200 baud
- Both need a micro usb power cable 

## Installation
Mac: [Arduino IDE](https://downloads.arduino.cc/arduino-1.8.13-macosx.zip)
Win: [Arduino IDE](https://downloads.arduino.cc/arduino-1.8.13-windows.exe)
Linux: [Arduino IDE](https://downloads.arduino.cc/arduino-1.8.13-linux64.tar.xz)
Linux ARM: [Arduino IDE](https://downloads.arduino.cc/arduino-1.8.13-linuxaarch64.tar.xz)

### Boards-Manager URL
File -> Preferences -> Additional Boards Manager URLs:
```http://arduino.esp8266.com/stable/package_esp8266com_index.json```

### MQTT Examples Library
Sketch -> Include Library -> Manage Libraries -> Search for: **PubSubClient** and install it.

### Usage:
#### Select an example for the chipset we are using (ESP8266)
File -> Examples -> PubSubClient -> mqtt_esp8266

Example Code:
```c
/*
 Basic ESP8266 MQTT example
 This sketch demonstrates the capabilities of the pubsub library in combination
 with the ESP8266 board/library.
 It connects to an MQTT server then:
  - publishes "hello world" to the topic "outTopic" every two seconds
  - subscribes to the topic "inTopic", printing out any messages
    it receives. NB - it assumes the received payloads are strings not binary
  - If the first character of the topic "inTopic" is an 1, switch ON the ESP Led,
    else switch it off
 It will reconnect to the server if the connection is lost using a blocking
 reconnect function. See the 'mqtt_reconnect_nonblocking' example for how to
 achieve the same result without blocking the main loop.
 To install the ESP8266 board, (using Arduino 1.6.4+):
  - Add the following 3rd party board manager under "File -> Preferences -> Additional Boards Manager URLs":
       http://arduino.esp8266.com/stable/package_esp8266com_index.json
  - Open the "Tools -> Board -> Board Manager" and click install for the ESP8266"
  - Select your ESP8266 in "Tools -> Board"
*/

#include <ESP8266WiFi.h>
#include <PubSubClient.h>

// Update these with values suitable for your network.

const char* ssid = "Codeworks";
const char* password = "codinginthesun";
const char* mqtt_server = "192.168.1.170";

WiFiClient espClient;
PubSubClient client(espClient);
unsigned long lastMsg = 0;
#define MSG_BUFFER_SIZE	(50)
char msg[MSG_BUFFER_SIZE];
int value = 0;

void setup_wifi() {

  delay(10);
  // We start by connecting to a WiFi network
  Serial.println();
  Serial.print("Connecting to ");
  Serial.println(ssid);

  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  randomSeed(micros());

  Serial.println("");
  Serial.println("WiFi connected");
  Serial.println("IP address: ");
  Serial.println(WiFi.localIP());
}

void callback(char* topic, byte* payload, unsigned int length) {
  Serial.print("Message arrived [");
  Serial.print(topic);
  Serial.print("] ");
  for (int i = 0; i < length; i++) {
    Serial.print((char)payload[i]);
  }
  Serial.println();

  // Switch on the LED if an 1 was received as first character
  if ((char)payload[0] == '1') {
    digitalWrite(BUILTIN_LED, LOW);   // Turn the LED on (Note that LOW is the voltage level
    // but actually the LED is on; this is because
    // it is active low on the ESP-01)
  } else {
    digitalWrite(BUILTIN_LED, HIGH);  // Turn the LED off by making the voltage HIGH
  }

}

void reconnect() {
  // Loop until we're reconnected
  while (!client.connected()) {
    Serial.print("Attempting MQTT connection...");
    // Create a random client ID
    String clientId = "ESP8266Client-";
    clientId += String(random(0xffff), HEX);
    // Attempt to connect
    if (client.connect(clientId.c_str())) {
      Serial.println("connected");
      // Once connected, publish an announcement...
      client.publish("outTopic", "Hey Mate!! what's up? my name is D1 Mini :)");
      // ... and resubscribe
      client.subscribe("inTopic");
    } else {
      Serial.print("failed, rc=");
      Serial.print(client.state());
      Serial.println(" try again in 5 seconds");
      // Wait 5 seconds before retrying
      delay(5000);
    }
  }
}

void setup() {
  pinMode(BUILTIN_LED, OUTPUT);     // Initialize the BUILTIN_LED pin as an output
  Serial.begin(115200);
  setup_wifi();
  client.setServer(mqtt_server, 1883);
  client.setCallback(callback);
}

void loop() {

  if (!client.connected()) {
    reconnect();
  }
  client.loop();

  unsigned long now = millis();
  if (now - lastMsg > 10000) {
    lastMsg = now;
    ++value;
    snprintf (msg, MSG_BUFFER_SIZE, "Heyyyyyyy!!!! I am D1Mini, what's up bro? #%ld", value);
    Serial.print("Publish message: ");
    Serial.println(msg);
    client.publish("outTopic", msg);
  }
}
```

- Modify what you want
- Select the board:
  - Tools -> Board -> Esp8266Boards -> NodeMCU V1
- Select port:
  - Tools -> Port -> _________
    - In my case is /dev/ttyUSB0
    - For windows normally is a COM port, COM-X, being X a number.
- Upload the code to the board:
  - Sketch -> upload
- Check the serial monitor to see the console outputs:
  - Tools -> Serial Monitor -> select 115200 baud speed
## Have fun and welcome to the MAKERS WORLD!!!!


