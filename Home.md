# 🛰️ Proyecto: Access Point IoT

**Autor:** Pablo Boada Rozo , Cristian Manuel Castañeda, Santiago Prieto \n
**Curso:** Internet of Things (IoT) – Universidad de La Sabana  
**Fecha:** Octubre de 2025  

---

## 🔧 Objetivo

Implementar un **Access Point IoT** con ESP32 que permita:

- Crear un punto de acceso WiFi local.  
- Servir una página web para la **configuración de red WiFi**.  
- Guardar credenciales (SSID y contraseña) en memoria.  
- Conectarse automáticamente a la red configurada en futuros arranques.  
- Permitir borrar las credenciales y reconfigurar la red.  

---

## 🧠 Descripción del funcionamiento

El programa utiliza el **ESP32** para crear un portal de configuración local.

1. Al encender el dispositivo:
   - Si existen credenciales guardadas, intenta conectarse automáticamente.  
   - Si no existen o la conexión falla, crea un **Access Point** (por ejemplo, `ESP32_Config`).  

2. El usuario se conecta al punto de acceso y abre en el navegador:
192.168.4.1

Allí encuentra un formulario para ingresar el **SSID** y la **contraseña** del WiFi deseado.

3. El ESP32 guarda las credenciales en la memoria **EEPROM o SPIFFS** (según configuración).  
Luego se reinicia y se conecta a la red ingresada.

4. Se agregó un **botón o endpoint especial** para **borrar las credenciales**, permitiendo volver al modo Access Point sin necesidad de flashear nuevamente el dispositivo.

---

## ⚙️ Librerías utilizadas

- `WiFi.h` → Control de red WiFi del ESP32.  
- `WebServer.h` → Servidor web embebido para servir las páginas.  
- `ArduinoJson.h` → Manejo de datos JSON para solicitudes y respuestas.  

> 📦 **Nota:** Asegurarse de instalar la librería **ArduinoJson (by Benoît Blanchon)** desde el gestor de librerías del IDE o mediante PlatformIO:
> ```bash
> pio lib install "ArduinoJson"
> ```

---

## 🧩 Funcionalidades principales

| Funcionalidad | Descripción |
|----------------|--------------|
| `setupAP()` | Crea el Access Point para configurar la red WiFi. |
| `handleRoot()` | Muestra la página principal de configuración. |
| `handleSave()` | Guarda SSID y contraseña enviados desde el formulario. |
| `handleDelete()` | Elimina las credenciales guardadas. |
| `connectToWiFi()` | Intenta conectar el ESP32 con las credenciales almacenadas. |
| `resetWiFi()` | Borra la memoria y reinicia el dispositivo. |

---

## 🧹 Borrado de credenciales WiFi

Se añadió una opción para **borrar las credenciales almacenadas**, lo que permite resetear el dispositivo a su estado inicial.  

**Opciones disponibles:**
1. **Desde la interfaz web:** botón “Borrar credenciales”.  
2. **Desde el hardware:** mantener presionado un botón físico conectado al pin configurado para “reset WiFi”.

Ambas opciones eliminan el SSID y la contraseña guardados en la memoria y reinician el ESP32 en modo Access Point.

---

## 🧰 Errores comunes y soluciones

| Error | Causa | Solución |
|-------|--------|-----------|
| `ArduinoJson.h: No such file or directory` | No está instalada la librería ArduinoJson. | Instalar desde **Herramientas → Administrar bibliotecas** o usar `pio lib install "ArduinoJson"`. |
| El ESP32 no crea el AP | Código detenido en conexión WiFi fallida. | Asegurar `WiFi.mode(WIFI_AP)` y `WiFi.softAP("ESP32_Config")` al iniciar. |
| No guarda las credenciales | No se llama `EEPROM.commit()` o `preferences.end()`. | Revisar lógica de guardado tras formulario. |

---

## 🚀 Próximos pasos / mejoras sugeridas

- Agregar autenticación para el portal web de configuración.  
- Permitir múltiples redes guardadas.  
- Mostrar en la interfaz el estado actual de conexión.  
- Integrar con una API REST o dashboard para gestión remota.  