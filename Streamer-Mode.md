# 🎥 Modo Streamer & Creadores de Contenido (`/streamer`)

Los streamers y creadores de contenido sufren constantemente filtraciones accidentales de contraseñas cuando escriben rápido en el chat sin la barra (`login miclave123` en lugar de `/login miclave123`).

---

## 🛡️ ¿Cómo Protege SmartLogin a los Streamers?

1. **Intercepción Proactiva en Chat:**  
   Si un jugador escribe por error su contraseña en el chat global, SmartLogin cancela el evento de chat antes de que llegue a otros jugadores o a los logs públicos, borra el mensaje y le envía un aviso privado con sonido de alerta.
2. **Ofuscación de Datos en GUIs:**  
   En todos los menús de seguridad (`/security`), las IPs reales se muestran como `***.***.***.***` y los correos como `u***@gmail.com`.
3. **Advertencia de Mapa QR:**  
   Al ejecutar `/2fa setup`, el plugin envía una advertencia en pantalla antes de mostrar el mapa con el código QR para que el streamer pueda ocultar su pantalla en OBS.

---

## 🎮 Comandos del Modo Streamer
- `/streamer` — Activa o desactiva el Modo Streamer individual.
- `/streamer status` — Muestra el estado actual de protección.

---

<div align="center">
  <table width="100%" style="border: none; background: transparent;">
    <tr>
      <td align="left" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki/Bedrock-and-Floodgate">
          <strong>◀ Anterior</strong><br/>
          <sub>Bedrock & PinPad</sub>
        </a>
      </td>
      <td align="center" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki">
          <strong>🏠 Índice</strong><br/>
          <sub>Wiki Principal</sub>
        </a>
      </td>
      <td align="right" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki/Migration-Guide">
          <strong>Siguiente ▶</strong><br/>
          <sub>Migración Universal</sub>
        </a>
      </td>
    </tr>
  </table>
</div>
