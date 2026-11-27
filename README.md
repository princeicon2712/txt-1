# txt-1

#include "BluetoothSerial.h"

BluetoothSerial SerialBT;

// GNSS UART Configuration
#define GNSS_RX 16
#define GNSS_TX 17

#define GNSS_BAUD 115200

HardwareSerial GNSS(2);

void setup() {

  // USB Serial
  Serial.begin(115200);

  // GNSS UART
  GNSS.begin(
    GNSS_BAUD,
    SERIAL_8N1,
    GNSS_RX,
    GNSS_TX
  );

  // Bluetooth Start
  SerialBT.begin("LC29H_GNSS");

  Serial.println("==========================");
  Serial.println(" LC29HDA GNSS SYSTEM");
  Serial.println("==========================");

  Serial.println("GNSS UART Started");
  Serial.println("Bluetooth: LC29H_GNSS");
  Serial.println("Waiting for GNSS Data...");
}

void loop() {

  // GNSS to Bluetooth + USB
  while (GNSS.available()) {

    char data = GNSS.read();

    Serial.write(data);

    SerialBT.write(data);
  }

  // Bluetooth to GNSS
  while (SerialBT.available()) {

    char command = SerialBT.read();

    GNSS.write(command);

    Serial.write(command);
  }

  // USB Serial to GNSS
  while (Serial.available()) {

    char command = Serial.read();

    GNSS.write(command);
  }
}
