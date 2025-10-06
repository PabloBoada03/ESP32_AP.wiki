# 📶 Proyecto: Aprovisionamiento de red WiFi con ESP32

**Autor:** Pablo Boada Rozo, Cristian Castañeda, Santiago Prieto  
**Curso:** Internet of Things (IoT) – Universidad de La Sabana  
**Profesor:** Fabián Parra  
**Fecha de entrega:** 06 de octubre de 2025  

---

## 🎯 Objetivo del proyecto

Diseñar e implementar una solución IoT basada en **ESP32** que permita la **configuración dinámica de red WiFi sin necesidad de reprogramar el dispositivo**, cumpliendo con los principios de diseño, documentación técnica y validación funcional.

---

## 🧩 Descripción general

El sistema permite configurar las credenciales WiFi (SSID y contraseña) mediante una **interfaz web local**.  
Una vez guardadas, el ESP32 se conecta automáticamente a la red configurada y almacena la información en **memoria no volátil (NVS)**.  

Si el dispositivo no puede conectarse o no tiene credenciales guardadas, inicia un **Access Point (AP)** con un **portal cautivo**, donde el usuario puede ingresar las nuevas credenciales.

---

## ⚙️ Funcionamiento del sistema

| Estado del dispositivo | Descripción |
|------------------------|--------------|
| **Modo STA (cliente)** | Si el ESP32 tiene credenciales guardadas, intenta conectarse automáticamente a la red WiFi. |
| **Modo AP (Access Point)** | Si no tiene credenciales o la conexión falla tras 15 segundos, crea un punto de acceso llamado `ESP32-Provision`. |
| **Portal cautivo / Web local** | El usuario accede a `192.168.4.1` para configurar SSID y contraseña. |
| **Reinicio automático** | Una vez guardadas las credenciales, el ESP32 se reinicia y se conecta a la red configurada. |
| **Reset de configuración** | Desde la interfaz web o por monitor serial se puede borrar la configuración guardada y volver al modo AP. |

---

## 🖥️ Interfaz web de configuración

Cuando el dispositivo está en modo AP, se puede acceder a:

**URL:** `http://192.168.4.1`

**Interfaz:**
- Formulario para ingresar SSID y contraseña.
- Botón para escanear redes disponibles.
- Botón para guardar credenciales.
- Botón para resetear la configuración WiFi.

---

## 📡 Endpoints REST implementados

| Método | URL | Descripción | Payload | Respuesta JSON |
|--------|-----|--------------|----------|----------------|
| **GET** | `/api/status` | Retorna el estado actual del WiFi (modo AP o STA). | - | `{ "connected": true, "ssid": "MiRed", "ip": "192.168.0.10" }` |
| **POST** | `/api/credentials` | Recibe SSID y contraseña para guardarlos en memoria. | `{ "ssid": "MiRed", "password": "12345678" }` | `{ "result": "ok", "restarting": true }` |
| **POST** | `/api/reset` | Elimina credenciales guardadas y reinicia el dispositivo. | - | `{ "result": "ok", "restarting": true }` |
| **GET** | `/scan` | Escanea y devuelve redes WiFi disponibles. | - | `[{"ssid":"Red1","rssi":-70,"enc":4},{"ssid":"Red2","rssi":-60,"enc":2}]` |

> 📦 **Headers comunes:**  
> `Content-Type: application/json`  

---

## 🧪 Colección Postman

Se adjunta una colección Postman con los siguientes endpoints:
- **GET** `/api/status`
- **POST** `/api/credentials`
- **POST** `/api/reset`
- **GET** `/scan`

**Archivo:** `ESP32_WiFi_Provisioning.postman_collection.json`

Cada petición incluye ejemplos de payloads y respuestas esperadas para verificación.

---

## 🔄 Timeout y reset manual

### ⏱ Timeout de conexión
- El ESP32 intenta conectarse por **15 segundos** con las credenciales guardadas.
- Si no lo logra, cambia automáticamente a **modo Access Point (AP)**.

### 🧹 Borrado de credenciales
- **Desde la web:** botón “Resetear credenciales” en la interfaz.  
- **Desde el monitor serial:** al iniciar, se muestra el mensaje  
Presione 'r' para borrar las credenciales guardadas.
Si el usuario escribe `r`, el dispositivo limpia la memoria NVS y reinicia en modo AP.

---

## 💾 Estructura del código

**Archivo principal:** `wifi_provisioning.ino`

### Principales funciones:
```cpp
void startAP();              // Inicia el modo Access Point
void startSTAWeb();          // Inicia servidor web en modo cliente
void handleRoot();           // Muestra la página HTML
void handleApiCredentials(); // Maneja POST de credenciales
void handleApiStatus();      // Devuelve estado WiFi en JSON
void handleApiReset();       // Resetea configuración WiFi
void handleScan();           // Escanea redes WiFi cercanas
void clearCredentials();     // Borra credenciales guardadas


### 🧱 Arquitectura del sistema

                ┌────────────────────┐
                │     Usuario        │
                │ (Smartphone / PC)  │
                └───────┬────────────┘
                        │ WiFi (192.168.4.1)
                        ▼
                ┌────────────────────┐
                │    ESP32 (AP)      │
                │ WebServer + DNS    │
                ├────────────────────┤
                │  /api/credentials  │
                │  /api/status       │
                │  /api/reset        │
                │  /scan             │
                └────────┬───────────┘
                         │
                         ▼
                ┌────────────────────┐
                │    Red WiFi        │
                │ (configurada)      │
                └────────────────────┘



<p align="center">
  <img src="[https://github.com/PabloBoada03/ESP32_AP/blob/main/IoT_AP.png](https://github.com/PabloBoada03/ESP32_AP/blob/main/IoT_AP.png)" alt="Diagrama" width="400">
</p>



⚡ Validación funcional

✅ El ESP32 inicia correctamente en modo AP cuando no tiene credenciales.
✅ Permite configurar SSID y contraseña mediante interfaz web amigable.
✅ Guarda credenciales en memoria no volátil (Preferences).
✅ Se reconecta automáticamente tras reinicio.
✅ Implementa timeout de conexión (15 segundos).
✅ Permite borrar credenciales por interfaz o por monitor serial.
✅ Endpoints REST documentados y probados con Postman.


🧰 Requisitos de instalación
Librerías necesarias

ArduinoJson (Benoît Blanchon)

WiFi.h

WebServer.h

DNSServer.h

Preferences.h

Instalar desde el Gestor de Librerías o con:

pio lib install "ArduinoJson"



