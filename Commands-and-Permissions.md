# 📜 Commands & Permissions Master Table

Complete documentation of all player and administrator commands and permissions.

---

## 👤 Player Commands (Default Permissions)

| Command | Aliases | Description |
| :--- | :--- | :--- |
| `/login <password>` | `/l` | Log into the server. |
| `/register <pass> <confirm>` | `/reg` | Register a new account. |
| `/changepassword <old> <new>` | `/changepass`, `/cp` | Change current password. |
| `/security` | `/seguridad` | Open the interactive Security & 2FA GUI. |
| `/streamer` | — | Toggle Streamer Mode privacy shield. |
| `/2fa setup` | — | Generate in-game QR code map for Google Authenticator. |
| `/2fa verify <code>` | — | Verify and activate 2FA OTP code. |
| `/2fa disable <code>` | — | Disable 2FA protection. |
| `/link` | `/vincular` | Generate code to link with Discord Bot. |
| `/tlink` | — | Generate link to connect with Telegram Bot. |
| `/email add <email>` | — | Link an email address for account recovery. |
| `/email verify <code>` | — | Validate the confirmation code sent to your email. |
| `/recover <email|telegram>` | — | Start account recovery process. |
| `/anvil login` | `/anvil register` | Visual login/register using Anvil GUI. |
| `/lang <language>` | `/language`, `/idioma` | Switch personal player language. |

---

## 👑 Administrator Commands (`smartlogin.admin`)

| Command | Description |
| :--- | :--- |
| `/smartlogin gui` | Open the interactive Administrator Control Panel GUI. |
| `/smartlogin diag` | Run full diagnostic audit on YAML integrity, TPS & latency. |
| `/smartlogin benchmark` | Real-time CPU speed benchmark for cryptographic hash engines. |
| `/smartlogin migrate <all|authme|...>` | Instant universal database migration. |
| `/smartlogin setpassword <user> <pass>` | Forcibly change any player password. |
| `/smartlogin reset2fa <user>` | Reset and unlink all 2FA methods for a player. |
| `/smartlogin unlink <user> [discord|email|all]` | Unlink specific security credentials. |
| `/smartlogin unregister <user>` | Remove a player account from the database. |
| `/smartlogin history <user>` | View authentication history and IP audit logs. |
| `/smartlogin setspawn` | Set the pre-login authentication spawn location. |
| `/smartlogin backup` | Create an instant SQLite database backup file. |
| `/smartlogin reload` | Hot-reload all configs, 2FA modules, and language files. |
| `/smartlogin resetsetup` | Reset the Setup Wizard and prompt OPs on join. |


---

<div align="center">
  <table width="100%" style="border: none; background: transparent;">
    <tr>
      <td align="left" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki/Migration-Guide">
          <strong>◀ Previous Page</strong><br/>
          <sub>Universal Migration</sub>
        </a>
      </td>
      <td align="center" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki">
          <strong>🏠 Wiki Index</strong><br/>
          <sub>Main Documentation</sub>
        </a>
      </td>
      <td align="right" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki/Home">
          <strong>Next Page ▶</strong><br/>
          <sub>Home & Manifesto</sub>
        </a>
      </td>
    </tr>
  </table>
</div>
