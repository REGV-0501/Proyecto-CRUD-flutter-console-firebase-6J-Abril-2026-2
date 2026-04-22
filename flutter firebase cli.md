Configurar Firebase en Flutter se ha vuelto mucho más sencillo gracias al **FlutterFire CLI**, pero para que funcione, primero necesitamos preparar los cimientos con **Node.js**.

Aquí tienes la guía paso a paso para dejar todo listo.

---

## 1. Instalación de Node.js y NPM (Global)

Para usar el CLI de Firebase, necesitas **npm** (Node Package Manager), que se instala automáticamente junto con **Node.js**.

### Software necesario
* **Instalador de Node.js:** Descargado desde el sitio oficial.
* **Permisos de Administrador:** Necesarios para la instalación global.

### Cómo verificar si ya está instalado
Abre tu terminal (PowerShell, CMD o Terminal de macOS/Linux) y escribe:
```bash
node -v
npm -v
```
* Si ves un número de versión (ej. `v20.11.0`), **ya lo tienes**.
* Si recibes un error de "comando no encontrado", sigue los pasos de abajo.

### Procedimiento de instalación (Paso a paso)
1.  **Descarga:** Ve a [nodejs.org](https://nodejs.org/) y descarga la versión **LTS** (es la más estable).
2.  **Ejecución:** Abre el instalador descargado.
3.  **Configuración:** Sigue el asistente. Asegúrate de que la casilla **"Add to PATH"** esté marcada (esto es lo que permite que sea "global").
4.  **Finalización:** Reinicia tu terminal para que reconozca los cambios.

---

## 2. Instalación de Firebase CLI

Una vez que `npm` funciona, instalaremos las herramientas de Firebase.

### Comando de instalación global
Ejecuta el siguiente comando en tu terminal:
```bash
npm install -g firebase-tools
```
> El flag `-g` indica que la instalación es **global**, permitiéndote usar el comando `firebase` en cualquier carpeta de tu computadora.

---

## 3. Acceso y Comandos de Firebase

### Cómo acceder con tu Cuenta de Google
Para vincular tu terminal con tu consola de Firebase, usa:
```bash
firebase login
```
1.  Se abrirá una ventana en tu navegador predeterminado.
2.  Selecciona tu cuenta de Google asociada a tu proyecto de Firebase.
3.  Acepta los permisos.
4.  En la terminal verás un mensaje de éxito: `Success! Logged in as user@gmail.com`.

### Cómo usar firebase-tools (Comandos útiles)
* **`firebase projects:list`**: Muestra todos tus proyectos creados en la consola.
* **`firebase logout`**: Cierra la sesión actual.
* **`firebase help`**: Muestra la lista completa de comandos disponibles.

---

## 4. Configurar Firebase en tu App Flutter

Ahora que tienes las herramientas básicas, el paso final específico para Flutter es instalar el **FlutterFire CLI**.

### Instalación del ejecutable de Dart
```bash
dart pub global activate flutterfire_cli
```

### Vinculación del proyecto
Ubícate en la raíz de tu proyecto de Flutter en la terminal y ejecuta:
```bash
flutterfire configure
```
1.  Selecciona tu proyecto de Firebase de la lista.
2.  Elige las plataformas (Android, iOS, Web).
3.  **Resultado:** El CLI generará automáticamente un archivo llamado `firebase_options.dart` dentro de tu carpeta `lib`, configurando todas las API Keys por ti.



---

### ¿Por qué Node.js es necesario?
Aunque Flutter usa Dart, las herramientas de línea de comandos de Firebase están escritas en JavaScript y corren sobre el motor de Node.js. Sin él, no podrías ejecutar los scripts de despliegue ni la vinculación automática.

¿Ya tienes algún proyecto creado en la Consola de Firebase o planeas crear uno nuevo desde la terminal?
