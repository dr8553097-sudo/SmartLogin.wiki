# ⚡ Guía de Migración Universal en 1 Segundo

SmartLogin cuenta con un motor de migración masiva por lotes (**Batch Transactions**) capaz de transferir más de **50.000 cuentas en ~1 segundo** sin causar caídas de TPS ni pérdidas de datos.

---

## 🔄 Plugins Compatibles

| Plugin de Origen | Datos Migrados | Soporte de Base de Datos |
| :--- | :--- | :--- |
| **AuthMe Reloaded** | Usuarios, Hashes, IPs, Fechas, Emails y Secretos TOTP | SQLite (`authme.db`) y MySQL |
| **nLogin** | Usuarios, Hashes, IPs, Emails, Discord IDs, Bedrock/Premium | SQLite (`database.db`) y MySQL |
| **FastLogin** | Sincronización de cuentas Java Premium originales | SQLite (`fastlogin.db`) |
| **CrazyLogin** | Usuarios y contraseñas legadas | SQLite (`accounts.db`) |
| **xAuth** | Usuarios y contraseñas | H2 Database y SQLite |
| **LoginSecurity** | Usuarios, hashes e IPs | SQLite (`LoginSecurity.db`) |

---

## 🚀 Cómo Ejecutar la Migración

### Opción A: Migración Total Automática (Recomendada)
```bash
/smartlogin migrate all
```
*SmartLogin escaneará automáticamente tu carpeta `plugins/`, detectará todos los plugins de login instalados e importará todas las cuentas de forma segura.*

### Opción B: Migración Específica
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
          <strong>◀ Anterior</strong><br/>
          <sub>Modo Streamer</sub>
        </a>
      </td>
      <td align="center" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki">
          <strong>🏠 Índice</strong><br/>
          <sub>Wiki Principal</sub>
        </a>
      </td>
      <td align="right" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki/Commands-and-Permissions">
          <strong>Siguiente ▶</strong><br/>
          <sub>Comandos & Permisos</sub>
        </a>
      </td>
    </tr>
  </table>
</div>
