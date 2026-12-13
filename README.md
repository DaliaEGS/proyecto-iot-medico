
# Proyecto IoT Médico

## Descripción

Sistema de transmisión de imágenes médicas mediante una arquitectura IoT, desarrollado con Python y Protocol Buffers.

## Objetivo

Implementar un flujo de comunicación entre dos nodos para comprimir, serializar, transmitir y reconstruir imágenes.

## Tecnologías

- Python 3.13
- Raspberry Pi 5
- Parrot OS
- Pillow
- OpenCV
- Protocol Buffers
- TCP/IP

## Arquitectura

### Nodo emisor
- Carga de imágenes.
- Compresión JPEG.
- Construcción del mensaje.
- Serialización Protocol Buffers.
- Transmisión.

### Nodo receptor
- Recepción del mensaje.
- Deserialización.
- Reconstrucción de imagen.
- Visualización y almacenamiento.

## Estado

En desarrollo.
