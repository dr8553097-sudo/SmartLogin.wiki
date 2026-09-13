# 📱 Suite de Autenticación de Dos Factores (2FA)

SmartLogin cuenta con la suite 2FA más avanzada del ecosistema de Minecraft, integrando 4 métodos independientes para proteger las cuentas del staff y de los jugadores.

---

## 1. 🗺️ Google Authenticator & TOTP (Códigos QR en Mapas)

Los jugadores no necesitan copiar textos largos ni tokens manuales:
1. El jugador escribe: `/2fa setup`
2. SmartLogin genera un **mapa interactivo en su mano** con el código QR renderizado en tiempo real.
3. El jugador abre su app móvil (**Google Authenticator, Authy, Microsoft Authenticator o 1Password**) y escanea el mapa.
4. El jugador confirma escribiendo: `/2fa verify <código_de_6_dígitos>`.
5. Recibe sus **códigos de respaldo de emergencia** en el chat y la protección 2FA queda activa.

---

## 2. 🤖 Bot de Discord (DMs & Aprobación en 1 Clic)

Vincula la cuenta de Minecraft con Discord para recibir solicitudes de inicio de sesión:
1. En Minecraft: el jugador pone `/link` y recibe un código de 6 dígitos (ej: `482910`).
2. En Discord: el jugador envía `/link 482910` o simplemente escribe `482910` en un mensaje privado (DM) al bot.
3. El bot asigna automáticamente el rol verificado en tu servidor de Discord.
4. Si alguien intenta entrar desde una nueva IP, el bot le manda un botón interactivo: **[Aprobar Acceso]** o **[Bloquear Intruso]**.

---

## 3. ✈️ Bot de Telegram (Códigos OTP Instantáneos)

Ideal para administradores y comunidades que prefieren Telegram:
1. El jugador pone `/tlink` y recibe su enlace directo al bot de Telegram.
2. Inicia el bot en Telegram y la cuenta queda vinculada.
3. Cada vez que inicie sesión o requiera recuperar su clave (`/recover telegram`), recibe un código OTP instantáneo en su chat de Telegram.

---

## 4. 📧 Correo Electrónico (SMTP)

Permite la verificación tradicional y recuperación de cuentas:
1. El jugador vincula su correo con `/email add usuario@dominio.com`.
2. Recibe un código de 6 dígitos en su bandeja de entrada.
3. Confirma con `/email verify <code>`.

---

<div align="center">
  <table width="100%" style="border: none; background: transparent;">
    <tr>
      <td align="left" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki/Cryptography-Argon2id">
          <strong>◀ Anterior</strong><br/>
          <sub>Criptografía Argon2id</sub>
        </a>
      </td>
      <td align="center" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki">
          <strong>🏠 Índice</strong><br/>
          <sub>Wiki Principal</sub>
        </a>
      </td>
      <td align="right" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki/Bedrock-and-Floodgate">
          <strong>Siguiente ▶</strong><br/>
          <sub>Bedrock & PinPad</sub>
        </a>
      </td>
    </tr>
  </table>
</div>
