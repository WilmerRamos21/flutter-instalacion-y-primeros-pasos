# Flutter: Instalación y Primeros Pasos en macOS

## Información del Proyecto

- Asignatura: Desarrollo de Aplicaciones Móviles
- Tema: Flutter: instalación y primeros pasos
- Estudiante: Adrian Ramos

## Objetivo

Instalar y configurar Flutter en macOS, verificar el entorno de desarrollo y ejecutar una aplicación de ejemplo modificada para mostrar números primos mediante un botón.

## Herramientas Utilizadas

* macOS
* Visual Studio Code
* Flutter SDK 3.44.1
* Dart SDK 3.12.1
* Android Studio
* Android Emulator
* Git y GitHub

## Instalación de Flutter

### 1. Descargar Flutter SDK

#### Se descargó Flutter desde el sitio oficial:

https://flutter.dev/docs/get-started/install

#### También puede descargarse mediante Git:

```bash
git clone https://github.com/flutter/flutter.git
```

#### También se puede utilizarlo mediante las extensiones de VSCode:
- Flutter
- Dart

#### La carpeta del SDK quedó ubicada en:
```bash
/Users/adrian_ramos/FlutterDev/flutter
```

### 2. Configurar Variables de Entorno

Se editó el archivo .zshrc:
```bash
sudo nano ~/.zshrc
```
Se agregó la siguiente línea:
``` bash
export PATH="$PATH:$HOME/FlutterDev/flutter/bin"
```
Se guardaron los cambios y se recargó la configuración:
```bash 
source ~/.zshrc
```

### 3. Verificar la Instalación

Se comprobó que Flutter estaba correctamente instalado:
``` bash
which flutter
```
Resultado:
``` bash
/Users/adrian_ramos/FlutterDev/flutter/bin/flutter
```

Posteriormente:
``` bash
flutter --version
```

Resultado:

``` bash 
Flutter 3.44.1
Dart 3.12.1
```

## Instalación de Android Studio

### 1. Descargar Android Studio

Se descargó e instaló Android Studio.

### 2. Instalar Android SDK

Desde Android Studio:

``` bash 
Settings
→ Android SDK
```

Se verificó la instalación del SDK de Android.

### 3. Instalar Android SDK Command-line Tools

Desde:

``` bash 
Settings
→ Android SDK
→ SDK Tools
```

Se instaló:

``` bash 
Android SDK Command-line Tools (latest)
```

### Configuración de Licencias Android

Se ejecutó:
``` bash 
flutter doctor --android-licenses
```

Se aceptaron todas las licencias escribiendo:

``` bash 
y
```

### Verificación del Entorno

Se ejecutó:

``` bash 
flutter doctor
```

Resultado:

``` bash 
[✓] Flutter
[✓] Android toolchain
[✓] Connected device
[✓] Network resources
```

Con esto quedó listo el entorno para desarrollar aplicaciones Android.

## Creación del Primer Proyecto Flutter

Se creó un proyecto nuevo:
``` bash
flutter create flutter_application_1
```
Ingresar al proyecto:
``` bash 
cd flutter_application_1
```

### Configuración del Emulador Android

Desde Android Studio:

``` bash 
Device Manager
→ Create Device
```

Se creó un dispositivo virtual Android y se inició el emulador.

Verificación:

``` bash 
flutter devices
```

Resultado:

``` bash 
sdk gphone16k arm64 (mobile)
```

### Ejecución de la Aplicación

Se ejecutó:
``` bash 
flutter run
```

La aplicación fue compilada y ejecutada correctamente en el emulador Android.

# Modificación de la Aplicación

Se agregó un botón para mostrar números primos.

## Funcionalidad:

* Al presionar el botón se generan números primos.
* Los números se muestran en pantalla.
* Se utilizó lenguaje Dart y widgets de Flutter.

## Evidencias

### Captura 1

- Instalación de Flutter.
----
![new](./screenshots/instalacion_flutter.png)
---

### Captura 2

- Resultado de flutter doctor.
---
![new](./screenshots/flutter_doctor.png)
---
### Captura 3

- Creación del proyecto Flutter.

---
![new](./screenshots/proyecto_creado.png)
---

### Captura 4

- Aplicación ejecutándose en el emulador.

---
![new](./screenshots/emulador_android.png)
---

### Captura 5

- Botón mostrando números primos.

---
![new](./screenshots/numeros_primos.png)
---

## Conclusiones

* Se instaló correctamente Flutter en macOS.
* Se configuró Android Studio y el SDK de Android.
* Se verificó el entorno mediante Flutter Doctor.
* Se creó y ejecutó una aplicación Flutter en un emulador Android.
* Se modificó la aplicación de ejemplo para mostrar números primos mediante un botón.
* Flutter facilita el desarrollo multiplataforma utilizando el lenguaje Dart y un sistema basado en widgets.

### Autor

Adrian Ramos
