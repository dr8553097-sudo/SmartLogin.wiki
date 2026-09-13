# 🚀 Guía de Instalación y Primeros Pasos

Bienvenido a la guía oficial de instalación de **SmartLogin**. Esta guía te llevará paso a paso desde los requisitos del entorno hasta el asistente de configuración inicial en el juego.

---

## 📋 Requisitos del Sistema

| Componente | Requisito Mínimo | Requisito Recomendado |
| :--- | :--- | :--- |
| **Software del Servidor** | Paper 1.21.x / Purpur 1.21.x | Paper 1.21.4 (Build 92+) |
| **Java Runtime** | Java 21 (Temurin / OpenJDK) | Eclipse Temurin JDK 21 |
| **Memoria RAM Servidor** | 2 GB libres | 4 GB+ para redes con alto tráfico |
| **Almacenamiento** | SQLite (Nativo, sin dependencias) | SQLite (WAL mode) o MySQL 8.0 / MariaDB |

### 🧩 Plugins Opcionales Compatibles
- **GeyserMC & Floodgate:** Habilita el soporte nativo para jugadores de Minecraft Bedrock (móviles, consolas y Windows 10/11) con teclado numérico PinPad y auto-login verificado.
- **FastLogin:** Sincronización transparente de cuentas Java Premium originales de Mojang.
- **ProtocolLib / PacketEvents:** Mejoras en paquetes visuales y mapas interactivos.
- **PlaceholderAPI (PAPI):** Marcadores de posición para el estado de autenticación y 2FA en TAB y scoreboards.

---

## 📥 Proceso de Instalación

1. **Descargar el Plugin:**  
   Obtén la versión más reciente `SmartLogin-1.0.0.jar` desde [Modrinth](https://modrinth.com/plugin/smartlogin-suite) o desde [GitHub Releases](https://github.com/dr8553097-sudo/SmartLogin/releases).
2. **Subir al Servidor:**  
   Coloca el archivo `SmartLogin-1.0.0.jar` dentro del directorio `/plugins/` de tu servidor.
3. **Iniciar el Servidor:**  
   Inicia tu servidor Minecraft. SmartLogin creará automáticamente la estructura de carpetas modulares en `plugins/SmartLogin/`:
   ```text
   plugins/SmartLogin/
   ├── config.yml          # Configuración general, HUD, streamer y lockdown
   ├── auth.yml            # Algoritmos de cifrado, Bedrock y Premium
   ├── database.yml        # Conexión SQLite y MySQL (HikariCP)
   ├── 2fa/
   │   ├── discord.yml     # Bot de Discord, DMs y webhooks de seguridad
   │   ├── telegram.yml    # Bot de Telegram y alertas de inicio de sesión
   │   ├── email.yml       # Servidor SMTP para códigos de recuperación
   │   └── totp.yml        # Google Authenticator y mapas QR
   └── lang/
       ├── es.yml          # Español
       ├── en.yml          # Inglés
       ├── pt.yml          # Portugués
       ├── fr.yml          # Francés
       ├── de.yml          # Alemán
       ├── ru.yml          # Ruso
       └── zh.yml          # Chino
   ```

---

## 🧙 Asistente de Configuración Inicial (Setup Wizard)

Cuando el primer jugador con rango **Operador (OP)** o permiso `smartlogin.admin` entra al servidor tras una instalación limpia, SmartLogin abrirá automáticamente un **Asistente Gráfico Interactivo (GUI)**:

1. **Selección de Idioma Principal:** Elige el idioma predeterminado del servidor con un solo clic.
2. **Elección del Motor de Base de Datos:** Configura SQLite nativo ultrarrápido con modo WAL o MySQL con pool de conexiones HikariCP.
3. **Ajuste de Políticas de Seguridad:** Configura la longitud mínima de contraseña, bloqueo de multicuentas por IP y modo streamer.
4. **Finalización:** El asistente guarda las configuraciones y aplica los cambios inmediatamente sin necesidad de reiniciar el servidor.

> 💡 **Nota:** Si deseas volver a ejecutar el asistente en cualquier momento, usa el comando:  
> `/smartlogin setup` o reinicia el estado con `/smartlogin resetsetup`.

---

<div align="center">
  <table width="100%" style="border: none; background: transparent;">
    <tr>
      <td align="left" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki/Home">
          <strong>◀ Anterior</strong><br/>
          <sub>Inicio & Manifiesto</sub>
        </a>
      </td>
      <td align="center" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki">
          <strong>🏠 Índice</strong><br/>
          <sub>Wiki Principal</sub>
        </a>
      </td>
      <td align="right" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki/Configuration">
          <strong>Siguiente ▶</strong><br/>
          <sub>Configuración (YAML)</sub>
        </a>
      </td>
    </tr>
  </table>
</div>
