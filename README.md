# Network Audit Tool (Educativo)
 **AVISO IMPORTANTE**
Este proyecto es exclusivamente educativo y está diseñado para entender conceptos de redes locales como ARP, descubrimiento de dispositivos y comportamiento de protocolos en entornos controlados.

El uso de esta herramienta en redes sin autorización es ilegal y puede violar leyes de ciberseguridad. Úsala únicamente en laboratorios propios o entornos de prueba.

---

## Descripción

Este proyecto es una herramienta gráfica desarrollada en Python que permite explorar y analizar dispositivos conectados a una red local.

Incluye una interfaz visual tipo “dashboard” para mostrar información de los dispositivos detectados como:

- Dirección IP
- Dirección MAC
- Fabricante (estimado por OUI)
- Hostname (si está disponible)
- Posible sistema operativo (estimación basada en TTL)
- Estado del dispositivo en la red

---

## Características

- Escaneo de red local mediante ARP cache
- Detección de fabricante por dirección MAC (OUI)
- Resolución de hostname
- Detección aproximada de sistema operativo
- Interfaz gráfica con Tkinter (modo oscuro)
- Visualización en tiempo real de dispositivos activos
- Simulación de manipulación de tráfico ARP (solo educativo)

---

## Conceptos que se exploran

Este proyecto ayuda a entender:

- Protocolo ARP (Address Resolution Protocol)
- Resolución IP ↔ MAC en redes locales
- Funcionamiento de tablas ARP
- Limitaciones de seguridad en redes LAN
- Técnicas de análisis de tráfico a bajo nivel

---

## Requisitos

- Python 3.x
- Windows / Linux (mejor con permisos de administrador local para pruebas)
- Librerías:

```bash
pip install scapy

Tkinter suele venir incluido con Python.

🚀 Ejecución

Ejecutar el programa principal:

python tienePotencia.py
⚠️ Advertencia ética

Este proyecto:

No debe usarse en redes públicas o ajenas
No debe utilizarse para interferir conexiones reales
No está diseñado para ataques ni intrusión
Está pensado para aprendizaje de redes y ciberseguridad defensiva

El autor no se hace responsable del mal uso de esta herramienta.

Notas técnicas
El sistema de detección de OS es heurístico, no exacto
El escaneo depende del caché ARP del sistema
La precisión varía según la red y permisos del sistema operativo

Objetivo del proyecto

Entender cómo funcionan las redes locales desde dentro, incluyendo cómo se comunican los dispositivos y cómo pueden analizarse sus conexiones en un entorno controlado.

Autor: lmfaogotdeleted

Proyecto personal con fines de aprendizaje en redes y seguridad informática.