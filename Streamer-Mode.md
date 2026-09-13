# 🎥 Streamer Mode & Content Creator Shield (`/streamer`)

Content creators and streamers frequently suffer accidental password leaks when typing quickly in chat without the leading slash (`login mypassword123` instead of `/login mypassword123`).

---

## 🛡️ How Streamer Mode Protects Creators

1. **Intelligent Chat Interceptor:**  
   If a creator accidentally sends their password to global chat, SmartLogin cancels the chat event before it reaches other players or public server logs, deletes the message, and sends a private warning sound and alert.
2. **GUI Data Masking:**  
   In all security GUIs (`/security`), real IP addresses are obfuscated as `***.***.***.***` and emails as `u***@domain.com`.
3. **QR Code Setup Warning:**  
   When running `/2fa setup`, SmartLogin sends an on-screen warning before placing the QR map in hand, allowing the streamer to hide their screen on OBS.

---

## 🎮 Streamer Commands
- `/streamer` — Toggle personal Streamer Mode on/off.
- `/streamer status` — Check current privacy shield status.


---

<div align="center">
  <table width="100%" style="border: none; background: transparent;">
    <tr>
      <td align="left" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki/Bedrock-and-Floodgate">
          <strong>◀ Previous Page</strong><br/>
          <sub>Bedrock & PinPad</sub>
        </a>
      </td>
      <td align="center" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki">
          <strong>🏠 Wiki Index</strong><br/>
          <sub>Main Documentation</sub>
        </a>
      </td>
      <td align="right" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki/Migration-Guide">
          <strong>Next Page ▶</strong><br/>
          <sub>Universal Migration</sub>
        </a>
      </td>
    </tr>
  </table>
</div>
