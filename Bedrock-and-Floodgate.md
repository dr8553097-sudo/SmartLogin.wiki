# 📱 Native Bedrock Edition Support (Geyser & Floodgate)

SmartLogin was architected from day one with full parity between **Java Edition** and **Bedrock Edition**.

---

## 🎮 Bedrock Player Features

### 1. Tactile PinPad GUI & Forms
Bedrock players on mobile devices, consoles (PlayStation, Xbox, Switch), and Windows 10/11 do not have to struggle with on-screen virtual chat keyboards:
- Upon joining, an interactive **Bedrock Form GUI** or custom 9-digit tactile keypad opens automatically.
- Players tap their PIN or password directly on screen.

### 2. Cryptographic Auto-Login with Floodgate API
If your network runs **Floodgate**:
- SmartLogin validates the genuine **XUID** and UUID of the player's Microsoft / Xbox Live account.
- The player connects directly into the game without being asked for a password.

### 3. Anti-Spoofing Defense
- Cracked Java players cannot bypass authentication by joining with Bedrock prefixes like `.Notch` or `*Notch`.
- SmartLogin validates the connection origin through the Floodgate API to ensure genuine Bedrock traffic.


---

<div align="center">
  <table width="100%" style="border: none; background: transparent;">
    <tr>
      <td align="left" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki/Two-Factor-Authentication">
          <strong>◀ Previous Page</strong><br/>
          <sub>2FA Suite & QR Maps</sub>
        </a>
      </td>
      <td align="center" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki">
          <strong>🏠 Wiki Index</strong><br/>
          <sub>Main Documentation</sub>
        </a>
      </td>
      <td align="right" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki/Streamer-Mode">
          <strong>Next Page ▶</strong><br/>
          <sub>Streamer Mode</sub>
        </a>
      </td>
    </tr>
  </table>
</div>
