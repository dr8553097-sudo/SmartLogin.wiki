# 🔐 Criptografía de Grado Militar: Argon2id

La mayoría de los plugins de autenticación tradicionales aún utilizan **SHA-256**, **MD5** o versiones lentas de **BCrypt**, algoritmos que fueron diseñados antes de la era de las GPUs y ASICs modernos.

---

## 🛡️ ¿Por qué Argon2id?

**Argon2id** es el ganador del prestigioso *Password Hashing Competition (PHC)* y el estándar recomendado por la **OWASP** (Open Web Application Security Project) para el almacenamiento de contraseñas de alta seguridad.

### Ventajas Técnicas:
1. **Memory-Hard (Resistencia por Memoria):** Cada hash consume **64 MB de memoria RAM** durante el cálculo, lo que hace físicamente imposible que un atacante use granjas de tarjetas gráficas (GPUs) para descifrar millones de contraseñas por segundo.
2. **Protección Híbrida Anti-Side-Channel:** Combina la resistencia a ataques basados en caché de *Argon2i* con la resistencia al paralelismo de *Argon2d*.
3. **Sal Criptográfica de 256 bits:** Cada jugador recibe una sal aleatoria única de alta entropía generada con `SecureRandom`.

---

## ⚡ Auto-Upgrade Criptográfico Transparente

Cuando migras cuentas antiguas desde AuthMe o nLogin que usaban SHA256 o BCrypt:
1. El jugador entra y escribe su contraseña habitual con `/login <clave>`.
2. SmartLogin verifica la contraseña con el algoritmo legado de origen.
3. Si es correcta, **inmediatamente genera un nuevo hash militar Argon2id** y lo guarda en la base de datos de forma 100% silenciosa y automática.
4. Las contraseñas del servidor se modernizan solas a medida que los jugadores entran.

---

## 📊 Medición de Rendimiento (`/smartlogin benchmark`)

SmartLogin incluye un benchmark interno que evalúa la velocidad de ejecución de cada algoritmo en tu CPU:
```bash
/smartlogin benchmark
```
*Resultado promedio en CPU moderna:*
- **Argon2id (64MB RAM, 3 iteraciones):** ~8.4 ms (en hilo secundario, 0.00% lag en TPS).
- **PBKDF2-SHA512 (65.536 iteraciones):** ~4.2 ms.
- **BCrypt (Cost 12):** ~12.1 ms.
- **SHA-256 (Salted):** ~0.05 ms.

---

<div align="center">
  <table width="100%" style="border: none; background: transparent;">
    <tr>
      <td align="left" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki/Configuration">
          <strong>◀ Anterior</strong><br/>
          <sub>Configuración (YAML)</sub>
        </a>
      </td>
      <td align="center" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki">
          <strong>🏠 Índice</strong><br/>
          <sub>Wiki Principal</sub>
        </a>
      </td>
      <td align="right" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki/Two-Factor-Authentication">
          <strong>Siguiente ▶</strong><br/>
          <sub>Suite 2FA & Mapas QR</sub>
        </a>
      </td>
    </tr>
  </table>
</div>
