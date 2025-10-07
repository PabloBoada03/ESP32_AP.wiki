# 🌐 Proyecto IoT – Aprovisionamiento Dinámico de Red WiFi con ESP32

## 📘 Descripción general

Este proyecto implementa un sistema IoT basado en **ESP32** que permite configurar de forma **dinámica la red WiFi**, sin necesidad de reprogramar el dispositivo.  
Cuando el ESP32 no tiene credenciales guardadas, crea un **punto de acceso (AP)** con una interfaz web local (portal cautivo).  
Desde esa página, el usuario puede ingresar el **SSID** y la **contraseña** de su red doméstica.  

Una vez guardadas las credenciales en memoria no volátil (**SPIFFS**), el ESP32 se reinicia y se conecta automáticamente a la red configurada.

---

## 🎯 Objetivo del proyecto

> Diseñar e implementar una solución IoT que permita al usuario configurar la red WiFi del ESP32 sin depender de la reprogramación, garantizando una experiencia amigable y confiable.

---

## ⚙️ Flujo de funcionamiento

1. **Inicio del ESP32**
   - El dispositivo revisa si hay credenciales guardadas en **SPIFFS**.
2. **Modo AP (sin credenciales)**
   - Si no las encuentra, activa un punto de acceso llamado **ESP32_Config**.
   - Inicia un **servidor web local** en `192.168.4.1`.
   - El usuario se conecta desde su teléfono o laptop a esta red.
3. **Portal cautivo**
   - Se muestra una página web donde el usuario puede ingresar:
     - Nombre de la red WiFi (SSID)
     - Contraseña
4. **Guardado de credenciales**
   - Los datos se almacenan en SPIFFS (`/wifi.json`).
5. **Reinicio automático**
   - El ESP32 reinicia y trata de conectarse a la red configurada.
6. **Modo estación (STA)**
   - Si la conexión es exitosa, el sistema queda listo para operar en red.
7. **Borrado de credenciales**
   - Se puede realizar:
     - Desde un botón físico conectado a un pin digital.
     - Desde una opción en la interfaz web.

---

## 📊 Diagrama de flujo

![Diagrama de flujo del aprovisionamiento WiFi](images/diagrama_flujo.png)

---

## 🧱 Conexión física del ESP32

<img src="images/conexion_esp32.jpg" alt="Conexión del ESP32 con botón de borrado" width="500">

**Componentes:**
- ESP32 DevKit
- Botón táctil o pulsador conectado a **GPIO 0**
- Fuente de alimentación 5V
- (Opcional) LED indicador de estado

---

## 💻 Código implementado

```cpp
#include <WiFi.h>
#include <WebServer.h>
#include <SPIFFS.h>
#include <ArduinoJson.h>

#define BUTTON_PIN 0  // Botón físico para borrar credenciales

WebServer server(80);
String ssid, password;

void setup() {
  Serial.begin(115200);
  pinMode(BUTTON_PIN, INPUT_PULLUP);

  if (!SPIFFS.begin(true)) {
    Serial.println("Error al montar SPIFFS");
    return;
  }

  // Verificar si se presionó el botón al iniciar
  if (digitalRead(BUTTON_PIN) == LOW) {
    Serial.println("Borrando credenciales...");
    SPIFFS.remove("/wifi.json");
    delay(1000);
  }

  if (!loadCredentials()) {
    startAPMode(); // Sin credenciales -> Modo AP
  } else {
    connectToWiFi(); // Con credenciales -> Intentar conexión
  }
}

void loop() {
  server.handleClient();
}

bool loadCredentials() {
  File file = SPIFFS.open("/wifi.json", "r");
  if (!file) return false;

  StaticJsonDocument<256> doc;
  DeserializationError error = deserializeJson(doc, file);
  file.close();

  if (error) return false;

  ssid = doc["ssid"].as<String>();
  password = doc["password"].as<String>();
  return true;
}

void saveCredentials(const String &ssid, const String &password) {
  StaticJsonDocument<256> doc;
  doc["ssid"] = ssid;
  doc["password"] = password;

  File file = SPIFFS.open("/wifi.json", "w");
  if (!file) return;
  serializeJson(doc, file);
  file.close();
}

void connectToWiFi() {
  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid.c_str(), password.c_str());
  Serial.println("Conectando a WiFi...");

  int attempts = 0;
  while (WiFi.status() != WL_CONNECTED && attempts < 20) {
    delay(500);
    Serial.print(".");
    attempts++;
  }

  if (WiFi.status() == WL_CONNECTED) {
    Serial.println("\n✅ Conectado a WiFi!");
    Serial.println(WiFi.localIP());
  } else {
    Serial.println("\n❌ Error al conectar. Iniciando modo AP...");
    startAPMode();
  }
}

void startAPMode() {
  WiFi.mode(WIFI_AP);
  WiFi.softAP("ESP32_Config", "12345678");
  Serial.println("Modo AP: Red 'ESP32_Config' activa en 192.168.4.1");

  server.on("/", HTTP_GET, []() {
    server.send(200, "text/html",
      "<form action='/save' method='post'>"
      "<h2>Configuración WiFi</h2>"
      "SSID: <input name='ssid'><br>"
      "Password: <input name='password' type='password'><br>"
      "<input type='submit' value='Guardar'>"
      "</form>"
      "<br><a href='/clear'>Borrar credenciales</a>");
  });

  server.on("/save", HTTP_POST, []() {
    ssid = server.arg("ssid");
    password = server.arg("password");
    saveCredentials(ssid, password);
    server.send(200, "text/html",
      "<h3>✅ Credenciales guardadas.</h3><p>Reiniciando...</p>");
    delay(2000);
    ESP.restart();
  });

  server.on("/clear", HTTP_GET, []() {
    SPIFFS.remove("/wifi.json");
    server.send(200, "text/html",
      "<h3>🗑️ Credenciales borradas. Reiniciando...</h3>");
    delay(2000);
    ESP.restart();
  });

  server.begin();
  Serial.println("Servidor web iniciado.");
}
```

---

## ⚠️ Errores comunes y soluciones

| Error | Causa | Solución |
|-------|--------|-----------|
| `ArduinoJson.h: No such file or directory` | Falta la librería ArduinoJson | Instalar desde **Gestor de Librerías → “ArduinoJson” (Benoit Blanchon, versión 6.x)** |
| `SPIFFS mount failed` | Sistema de archivos no inicializado | Usar `SPIFFS.begin(true)` para formatear si es la primera vez |
| No se muestra el portal web | No estás conectado al AP del ESP32 | Conectarse a la red **ESP32_Config** y entrar a `http://192.168.4.1` |
| No guarda credenciales | Error en el archivo JSON | Borrar manualmente `/wifi.json` o usar la opción “Borrar credenciales” |

---

## 🔄 Cómo borrar las credenciales guardadas

Puedes hacerlo de **dos formas**:

### 🧠 1. Desde el portal web
- Entra a `http://192.168.4.1`
- Haz clic en el enlace **“Borrar credenciales”**
- El ESP32 eliminará el archivo `/wifi.json` y se reiniciará.

### 🔘 2. Desde el botón físico
- Conecta un pulsador entre **GPIO 0** y **GND**.
- Manténlo presionado mientras el ESP32 se inicia.
- Se borrará el archivo de configuración y volverá al modo AP.

---

## ✅ Validación del sistema

1. **Prueba 1:** Encender sin credenciales → se activa AP “ESP32_Config”.  
2. **Prueba 2:** Conectarse y enviar SSID/Password → se guarda `/wifi.json`.  
3. **Prueba 3:** Reinicio → el ESP32 se conecta automáticamente al WiFi.  
4. **Prueba 4:** Presionar botón o usar enlace “Borrar credenciales” → archivo eliminado y retorno a modo AP.  
5. **Prueba 5:** Reinicio posterior → vuelve a AP, listo para nueva configuración.

---

## 📸 Capturas del sistema

### Portal cautivo
![Portal cautivo ESP32](images/portal_cautivo.png)

### Diagrama de flujo
![Flujo de funcionamiento](images/diagrama_flujo.png)

### Conexión física
<img src="images/conexion_esp32.jpg" alt="Conexión física del ESP32" width="500">

---

## 🧠 Conclusión

El proyecto cumple el objetivo de **aprovisionamiento dinámico WiFi en IoT**, evitando la reprogramación del dispositivo y ofreciendo una experiencia de usuario intuitiva mediante un portal local.  
Su estructura modular y el uso de **SPIFFS + ArduinoJson** garantizan persistencia, compatibilidad y facilidad de mantenimiento.

---

**Autor:** Pablo Boada Rozo, Santiago Prieto, Cristian Castañeda
**Materia:** Internet of Things – Universidad de La Sabana  
**Año:** 2025  
