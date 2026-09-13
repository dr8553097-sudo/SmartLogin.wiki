# ⚡ Universal 1-Second Database Migration

SmartLogin includes a high-performance **Batch Transaction Migration Engine** capable of transferring **50,000+ player accounts in ~1 second** with zero TPS drops and zero data loss.

---

## 🔄 Supported Legacy Authentication Plugins

| Source Plugin | Migrated Data | Supported Backends |
| :--- | :--- | :--- |
| **AuthMe Reloaded** | Usernames, Password Hashes, IPs, Timestamps, Emails, TOTP Secrets | SQLite (`authme.db`) & MySQL |
| **nLogin** | Usernames, Hashes, IPs, Emails, Discord IDs, Bedrock/Premium Status | SQLite (`database.db`) & MySQL |
| **FastLogin** | Mojang Java Premium status synchronization | SQLite (`fastlogin.db`) |
| **CrazyLogin** | Usernames & legacy password hashes | SQLite (`accounts.db`) |
| **xAuth** | Usernames & password hashes | H2 Database & SQLite |
| **LoginSecurity** | Usernames, hashes & IPs | SQLite (`LoginSecurity.db`) |

---

## 🚀 How to Execute Migration

### Option A: Complete Automatic Migration (Recommended)
```bash
/smartlogin migrate all
```
*SmartLogin scans your `plugins/` folder, detects all installed authentication plugins, and imports all accounts seamlessly.*

### Option B: Targeted Migration
```bash
/smartlogin migrate authme
/smartlogin migrate nlogin
/smartlogin migrate fastlogin
/smartlogin migrate crazylogin
/smartlogin migrate xauth
/smartlogin migrate loginsecurity
```


---

<div align="center">
  <table width="100%" style="border: none; background: transparent;">
    <tr>
      <td align="left" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki/Streamer-Mode">
          <strong>◀ Previous Page</strong><br/>
          <sub>Streamer Mode</sub>
        </a>
      </td>
      <td align="center" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki">
          <strong>🏠 Wiki Index</strong><br/>
          <sub>Main Documentation</sub>
        </a>
      </td>
      <td align="right" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki/Commands-and-Permissions">
          <strong>Next Page ▶</strong><br/>
          <sub>Commands & Permissions</sub>
        </a>
      </td>
    </tr>
  </table>
</div>
