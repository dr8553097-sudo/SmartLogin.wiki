# 📜 Comandos & Permisos Oficiales

Lista completa de comandos disponibles para jugadores y administradores.

---

## 👤 Comandos de Jugador (Sin Permiso Especial)

| Comando | Alias | Descripción |
| :--- | :--- | :--- |
| `/login <contraseña>` | `/l` | Inicia sesión en el servidor. |
| `/register <contraseña> <confirmar>` | `/reg` | Registra una nueva cuenta. |
| `/changepassword <antigua> <nueva>` | `/changepass`, `/cp` | Cambia la contraseña actual. |
| `/security` | `/seguridad` | Abre el Centro de Seguridad y 2FA interactivo. |
| `/streamer` | — | Activa o desactiva la protección de modo streamer. |
| `/2fa setup` | — | Genera el mapa con código QR para Google Authenticator. |
| `/2fa verify <código>` | — | Confirma la vinculación del código 2FA. |
| `/2fa disable <código>` | — | Desactiva la protección 2FA. |
| `/link` | `/vincular` | Genera código para vincular cuenta con el Bot de Discord. |
| `/tlink` | — | Genera enlace para vincular con el Bot de Telegram. |
| `/email add <correo>` | — | Registra un correo electrónico para recuperación. |
| `/email verify <código>` | — | Valida el código enviado al correo. |
| `/recover <email|telegram>` | — | Inicia el proceso de recuperación de contraseña. |
| `/anvil login` | `/anvil register` | Abre el menú de autenticación visual con yunque. |
| `/lang <idioma>` | `/idioma`, `/language` | Cambia el idioma individual del jugador. |

---

## 👑 Comandos de Administrador (`smartlogin.admin`)

| Comando | Descripción |
| :--- | :--- |
| `/smartlogin gui` | Abre el Panel de Control interactivo de Administrador. |
| `/smartlogin diag` | Ejecuta diagnóstico de integridad de archivos y latencia. |
| `/smartlogin benchmark` | Prueba de velocidad en tiempo real de los algoritmos criptográficos. |
| `/smartlogin migrate <all|authme|nlogin|...>` | Migración masiva e instantánea de bases de datos. |
| `/smartlogin setpassword <usuario> <clave>` | Cambia forzosamente la contraseña de cualquier jugador. |
| `/smartlogin reset2fa <usuario>` | Restablece y desvincula todos los métodos 2FA de un jugador. |
| `/smartlogin unlink <usuario> [discord|email|all]` | Desvincula métodos específicos de seguridad. |
| `/smartlogin unregister <usuario>` | Elimina una cuenta de la base de datos. |
| `/smartlogin history <usuario>` | Muestra el historial de inicios de sesión e IPs. |
| `/smartlogin setspawn` | Establece el punto de spawn de autenticación en tu posición. |
| `/smartlogin backup` | Genera una copia de seguridad SQLite en segundos. |
| `/smartlogin reload` | Recarga en caliente todas las configuraciones e idiomas. |
| `/smartlogin resetsetup` | Reinicia el Setup Wizard inicial y desconecta a los jugadores. |

---

<div align="center">
  <table width="100%" style="border: none; background: transparent;">
    <tr>
      <td align="left" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki/Migration-Guide">
          <strong>◀ Anterior</strong><br/>
          <sub>Migración Universal</sub>
        </a>
      </td>
      <td align="center" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki">
          <strong>🏠 Índice</strong><br/>
          <sub>Wiki Principal</sub>
        </a>
      </td>
      <td align="right" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki/Home">
          <strong>Siguiente ▶</strong><br/>
          <sub>Inicio & Manifiesto</sub>
        </a>
      </td>
    </tr>
  </table>
</div>
