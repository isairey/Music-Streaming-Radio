<div align="center">

<img width="150" src="https://github.com/isairey.png" />

# 📻 Xamarin Music Streaming Radio

### Aplicación de radio online con Xamarin.Forms 🚀

<p align="center">
  Xamarin Music Streaming Radio es una aplicación multiplataforma desarrollada con <b>Xamarin.Forms</b>, enfocada en reproducción de radio online, metadata dinámica y audio en segundo plano.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Xamarin.Forms-CrossPlatform-3498DB?style=for-the-badge&logo=xamarin">
  <img src="https://img.shields.io/badge/.NET%20Standard-2.0-purple?style=for-the-badge&logo=dotnet">
  <img src="https://img.shields.io/badge/Android-Supported-success?style=for-the-badge&logo=android">
  <img src="https://img.shields.io/badge/iOS-Supported-black?style=for-the-badge&logo=apple">
  <img src="https://img.shields.io/badge/Open%20Source-Yes-brightgreen?style=for-the-badge">
</p>

<p align="center">
  <a href="#-preview">Preview</a> •
  <a href="#-características">Características</a> •
  <a href="#-tecnologías-utilizadas">Tecnologías</a> •
  <a href="#-instalación">Instalación</a> •
  <a href="#-roadmap">Roadmap</a>
</p>

</div>

---

# 🌊 Acerca del Proyecto

**Xamarin Music Streaming Radio** es una aplicación de streaming enfocada en estaciones de radio online con soporte para:

- 📻 SHOUTCast
- 🌐 IceCast
- 🎵 Metadata dinámica
- 🔄 Actualización en tiempo real
- 🎧 Reproducción en segundo plano

El proyecto fue desarrollado utilizando Xamarin.Forms y .NET Standard 2.0 para crear una experiencia nativa multiplataforma tanto en Android como en iOS.

La aplicación implementa soluciones personalizadas de reproducción multimedia utilizando APIs nativas:

- 🍎 AVPlayer en iOS
- 🤖 Background Services en Android

---

# 📸 Preview

<div align="center">

<img src="screenshot.png" width="1000"/>

</div>

---

# ✨ Características

# 📻 Streaming de Radio Online

- 🌐 Streaming en tiempo real
- 📡 Compatibilidad SHOUTCast
- 📡 Compatibilidad IceCast
- 🎵 Reproducción continua
- 🔊 Audio optimizado

---

# 🎧 Reproducción Multimedia

- ▶️ Play / Stop
- ⏯️ Controles multimedia
- 🎚️ Gestión de audio en segundo plano
- 🔄 Reconexión automática
- 📶 Manejo de interrupciones de red

---

# 📝 Metadata Dinámica

- 🎼 Metadata basada en tiempo
- 🖼️ Actualización dinámica de album art
- 📻 Información en tiempo real
- 🔄 Refresh automático
- 📡 Sincronización con servidor

---

# 📱 Experiencia Nativa

- 🍎 Integración con AVPlayer
- 🤖 Android Background Service
- 🔒 LockScreen Media Controls
- 🎧 Media Session Support
- ⚡ Optimización multiplataforma

---

# 🚀 Arquitectura Personalizada

- 🧩 Dependency Injection
- 📦 Interfaces compartidas
- 🎵 IAudioPlayer abstraction
- 🔥 Native Implementations
- ⚡ Código modular

---

# 🎥 Demo

<div align="center">

https://user-images.githubusercontent.com/demo/xamarin-radio-demo.mp4

</div>

---

# 🛠️ Tecnologías Utilizadas

## 📱 Desarrollo Mobile

<p>
  <img src="https://skillicons.dev/icons?i=cs,visualstudio,dotnet" />
</p>

- Xamarin.Forms
- C#
- .NET Standard 2.0
- Visual Studio

---

## 🎵 Multimedia

- AVPlayer (iOS)
- Android Media Services
- SHOUTCast
- IceCast
- Background Audio APIs

---

## ⚙️ Arquitectura

- Dependency Injection
- Interface Abstraction
- Native Platform Services
- Cross Platform Shared Logic

---

## 🎨 UI & UX

- Native UI
- LockScreen Controls
- Background Playback
- Dynamic Metadata Display

---

## 🧰 Herramientas

<p>
  <img src="https://skillicons.dev/icons?i=git,github,visualstudio" />
</p>

- Git & GitHub
- Visual Studio
- Xamarin SDK

---

# 📂 Estructura del Proyecto

```bash
XamarinMusicStreaming/
│
├── Core/
│   ├── Interfaces/          # IAudioPlayer
│   ├── Models/              # LiveInfo y modelos
│   ├── Services/            # Servicios compartidos
│   └── Utils/               # Utilidades
│
├── Android/                 # Implementación Android
├── iOS/                     # Implementación iOS
├── Assets/                  # Recursos gráficos
└── README.md
```

---

# ⚡ Instalación

## 1️⃣ Clonar el repositorio

```bash
git clone https://github.com/isairey/XamarinMusicStreaming.git
cd XamarinMusicStreaming
```

---

# 🔥 Requisitos

- Visual Studio 2022
- Xamarin SDK
- .NET Standard 2.0
- Android SDK
- Xcode (macOS para iOS)

---

# ▶️ Ejecutar Android

Seleccionar:

```bash
Android Project
```

Y ejecutar desde Visual Studio.

---

# 🍎 Ejecutar iOS

Seleccionar:

```bash
iOS Project
```

O ejecutar desde Xcode/macOS.

---

# 🚀 Funcionalidades Completadas

## ✅ Implementado

- 📻 Streaming online
- 🎵 Background audio
- 📝 Dynamic metadata
- 🖼️ Album art dinámico
- 🔄 Metadata en tiempo real
- 🔒 LockScreen controls
- ⚡ Reproducción nativa
- 🌐 Compatibilidad SHOUTCast / IceCast

---

# 📊 Roadmap

## 🚧 Próximamente

- 🔥 Observable metadata updates
- 📱 Compatibilidad Android legacy
- ⚡ Mejor manejo de buffering
- 🎶 Ecualizador multimedia
- ☁️ Caché inteligente
- ❤️ Favoritos y playlists
- 🎧 Android Auto support

---

# 💡 Arquitectura del Proyecto

## 🎵 IAudioPlayer Interface

La aplicación utiliza una interfaz compartida:

```csharp
IAudioPlayer
```

Implementada de forma nativa para:

- 🍎 iOS
- 🤖 Android

Esto permite mantener:

- 📦 Código compartido
- ⚡ Lógica centralizada
- 🎧 Reproducción nativa optimizada

---

# 🤝 Contribuciones

Las contribuciones son bienvenidas ❤️

## Pasos para contribuir

1. Haz Fork del proyecto
2. Crea una rama

```bash
git checkout -b feature/nueva-funcion
```

3. Realiza tus cambios
4. Haz commit

```bash
git commit -m "✨ Nueva funcionalidad"
```

5. Haz push

```bash
git push origin feature/nueva-funcion
```

6. Abre un Pull Request 🚀

---

# 👨‍💻 Autor

<div align="center">

<img src="https://github.com/isairey.png" width="120" style="border-radius:50%" />

## Isai Reyes

Desarrollador Full Stack apasionado por aplicaciones multimedia, streaming y desarrollo multiplataforma.

</div>

---

# 🌟 Apoya el Proyecto

Si te gusta Xamarin Music Streaming Radio:

⭐ Dale una estrella al repositorio  
🍴 Haz Fork del proyecto  
📢 Compártelo con otros desarrolladores

---

# 📜 Licencia

Este proyecto está bajo la licencia **MIT**.

---

# ⚠️ Disclaimer

> Este proyecto fue desarrollado con fines educativos y multimedia.
> El contenido transmitido pertenece a sus respectivos propietarios.

---

<div align="center">

### 📻 Xamarin Music Streaming Radio — Streaming multiplataforma moderno.

</div>
