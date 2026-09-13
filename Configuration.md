# ⚙️ Guía Completa de Configuración (YAML)

SmartLogin está diseñado bajo una arquitectura modular y limpia. Cada archivo YAML cuenta con documentación detallada en comentarios y encabezados artísticos en ASCII.

---

## 📄 Archivo Principal: `config.yml`

### 1. General (`general`)
```yaml
general:
  # Idioma por defecto (es, en, pt, fr, de, ru, zh)
  default-language: "es"

  # Auto-detecta el idioma del cliente del jugador al entrar
  auto-detect-client-language: true

  # Tiempo límite en segundos para autenticarse antes del kick
  auth-timeout-seconds: 60

  # Límite de cuentas registradas por dirección IP (0 = desactivado)
  max-accounts-per-ip: 10

  # Usuarios exentos del límite de IP
  ip-limit-bypass-users:
    - "Admin"
    - "Owner"
```

### 2. Políticas de Contraseña & Anti-Fuerza Bruta (`password-policy`)
```yaml
password-policy:
  min-length: 6
  max-length: 32
  max-login-attempts: 5
  disallowed-passwords:
    - "123456"
    - "12345678"
    - "password"
    - "contrasena"
    - "admin"
    - "minecraft"
```

### 3. Modo Streamer & Creadores de Contenido (`streamer-protection`)
```yaml
streamer-protection:
  enabled: true
  mask-ips: true              # Ofusca IPs en menús (***.***.***.***)
  mask-emails-and-ids: true   # Ofusca correos (u***@dominio.com) y Discord IDs
  anti-chat-password-leak: true # Intercepta contraseñas enviadas al chat sin /login
  alert-on-intercepted-leak: true
  warn-on-2fa-qr-setup: true
```

---

## 🔒 Archivo de Criptografía: `auth.yml`

```yaml
# Algoritmo de Hashing Criptográfico
# Opciones: "ARGON2ID" (Recomendado), "PBKDF2_SHA512", "BCRYPT", "SHA256"
hashing:
  algorithm: "ARGON2ID"
  salt-bytes: 32

# Reconexión Rápida SessionShield
session-shield:
  enabled: true
  session-duration-minutes: 60

# Detección Bedrock (Geyser & Floodgate)
bedrock:
  auto-login-enabled: true
  strict-floodgate-validation: true
  allowed-prefixes:
    - "."
    - "*"
    - "_"

# Auto-Login Java Premium
premium:
  auto-login-enabled: true
  strict-texture-signature-check: true
```

---

<div align="center">
  <table width="100%" style="border: none; background: transparent;">
    <tr>
      <td align="left" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki/Installation">
          <strong>◀ Anterior</strong><br/>
          <sub>Instalación & Setup</sub>
        </a>
      </td>
      <td align="center" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki">
          <strong>🏠 Índice</strong><br/>
          <sub>Wiki Principal</sub>
        </a>
      </td>
      <td align="right" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki/Cryptography-Argon2id">
          <strong>Siguiente ▶</strong><br/>
          <sub>Criptografía Argon2id</sub>
        </a>
      </td>
    </tr>
  </table>
</div>
