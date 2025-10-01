# kode-Ardino-untuk-monitoring-kelembapan-kandang-ayam-
kode ESP8266 untuk monitoring kandang ayam dengan kontrol lampu otomatis berdasarkan suhu menggunakan Blynk
#define BLYNK_PRINT Serial
#include <ESP8266WiFi.h>
#include <BlynkSimpleEsp8266.h>
#include <DHT.h>

// Token Blynk
char auth[] = "Your_Blynk_Auth_Token";

// WiFi credentials
char ssid[] = "Your_WiFi_SSID";
char pass[] = "Your_WiFi_Password";

// Pin definitions
#define DHT_PIN D2           // Pin data DHT11
#define LAMP_PIN D1          // Pin kontrol lampu
#define DHT_TYPE DHT11       // Tipe sensor DHT

DHT dht(DHT_PIN, DHT_TYPE);

// Variabel untuk monitoring
float temperature;
float humidity;
bool lampStatus = false;

// Threshold suhu untuk kontrol lampu
float tempThreshold = 30.0;  // Suhu threshold dalam Celsius

// Timer untuk pembacaan sensor
BlynkTimer timer;

void setup() {
  Serial.begin(115200);
  
  // Inisialisasi pin
  pinMode(LAMP_PIN, OUTPUT);
  digitalWrite(LAMP_PIN, LOW);
  
  // Inisialisasi sensor DHT
  dht.begin();
  
  // Koneksi ke Blynk
  Blynk.begin(auth, ssid, pass);
  
  // Setup timer untuk membaca sensor setiap 2 detik
  timer.setInterval(2000L, readSensorData);
  
  Serial.println("Sistem Monitoring Kandang Ayam Started");
}

void loop() {
  Blynk.run();
  timer.run();
}

// Fungsi untuk membaca data sensor
void readSensorData() {
  temperature = dht.readTemperature();
  humidity = dht.readHumidity();
  
  // Cek jika pembacaan sensor gagal
  if (isnan(temperature) || isnan(humidity)) {
    Serial.println("Gagal membaca sensor DHT!");
    return;
  }
  
  // Kontrol lampu otomatis berdasarkan suhu
  controlLampAuto();
  
  // Kirim data ke Blynk
  Blynk.virtualWrite(V0, temperature);
  Blynk.virtualWrite(V1, humidity);
  Blynk.virtualWrite(V2, lampStatus ? 1 : 0);
  
  // Tampilkan di Serial Monitor
  Serial.print("Suhu: ");
  Serial.print(temperature);
  Serial.print("°C | Kelembaban: ");
  Serial.print(humidity);
  Serial.print("% | Lamp: ");
  Serial.println(lampStatus ? "ON" : "OFF");
}

// Fungsi kontrol lampu otomatis
void controlLampAuto() {
  if (temperature < tempThreshold) {
    digitalWrite(LAMP_PIN, HIGH);
    lampStatus = true;
  } else {
    digitalWrite(LAMP_PIN, LOW);
    lampStatus = false;
  }
}

// Fungsi untuk kontrol manual lampu dari Blynk (Virtual Pin V3)
BLYNK_WRITE(V3) {
  int pinValue = param.asInt();
  
  if (pinValue == 1) {
    // Mode manual ON
    digitalWrite(LAMP_PIN, HIGH);
    lampStatus = true;
  } else {
    // Kembali ke mode otomatis
    controlLampAuto();
  }
}

// Fungsi untuk mengatur threshold suhu dari Blynk (Virtual Pin V4)
BLYNK_WRITE(V4) {
  tempThreshold = param.asFloat();
  Serial.print("Threshold suhu diubah menjadi: ");
  Serial.println(tempThreshold);
}

// Fungsi untuk notifikasi jika suhu terlalu tinggi
void checkTemperatureAlert() {
  if (temperature > 35.0) {  // Suhu kritis
    Blynk.notify("Peringatan! Suhu kandang terlalu tinggi: " + String(temperature) + "°C");
  }
}
