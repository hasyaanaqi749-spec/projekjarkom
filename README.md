# projekjarkom
#include <SPI.h>
#include <MFRC522.h>

// Konfigurasi pin ESP32
#define SS_PIN   5
#define RST_PIN  21

MFRC522 rfid(SS_PIN, RST_PIN);

void setup() {
  Serial.begin(115200);
  delay(1000);

  Serial.println();
  Serial.println("================================");
  Serial.println("       TEST RFID RC522");
  Serial.println("================================");

  // Memulai komunikasi SPI ESP32
  SPI.begin(18, 19, 23, SS_PIN);

  // Memulai modul RFID
  rfid.PCD_Init();
  delay(100);

  // Mengecek komunikasi dengan RC522
  byte version = rfid.PCD_ReadRegister(MFRC522::VersionReg);

  Serial.print("Versi RFID: 0x");
  Serial.println(version, HEX);

  if (version == 0x00 || version == 0xFF) {
    Serial.println("STATUS: RFID TIDAK TERDETEKSI!");
    Serial.println("Periksa kabel dan sambungan RC522.");
  } else {
    Serial.println("STATUS: RFID BERHASIL TERHUBUNG!");
    Serial.println("Silakan tempelkan kartu RFID.");
  }

  Serial.println("================================");
}

void loop() {

  // Mengecek apakah ada kartu baru
  if (!rfid.PICC_IsNewCardPresent()) {
    return;
  }

  // Membaca UID kartu
  if (!rfid.PICC_ReadCardSerial()) {
    return;
  }

  Serial.println();
  Serial.println("KARTU RFID TERDETEKSI!");

  Serial.print("UID KARTU: ");

  for (byte i = 0; i < rfid.uid.size; i++) {
    Serial.printf("%02X", rfid.uid.uidByte[i]);

    if (i < rfid.uid.size - 1) {
      Serial.print(":");
    }
  }

  Serial.println();

  Serial.print("JENIS KARTU: ");
  MFRC522::PICC_Type type = rfid.PICC_GetType(rfid.uid.sak);
  Serial.println(rfid.PICC_GetTypeName(type));

  Serial.println("PEMBACAAN BERHASIL!");
  Serial.println("--------------------------------");

  // Mengakhiri komunikasi dengan kartu
  rfid.PICC_HaltA();
  rfid.PCD_StopCrypto1();

  delay(500);
}
