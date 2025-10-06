# 🛰️ Proyecto: Access Point IoT

**Autor:** Pablo Boada Rozo  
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