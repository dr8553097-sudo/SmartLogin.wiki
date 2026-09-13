# 🔐 Military-Grade Cryptography: Argon2id

Traditional Minecraft authentication plugins still rely on **SHA-256**, **MD5**, or slow legacy **BCrypt**, algorithms designed before the era of modern GPU clusters and ASIC miners.

---

## 🛡️ Why Argon2id?

**Argon2id** is the official winner of the international *Password Hashing Competition (PHC)* and the standard recommended by **OWASP** (Open Web Application Security Project) for top-tier password security.

### Technical Advantages:
1. **Memory-Hard Defense:** Each hash computation allocates **64 MB of RAM**, making it computationally and economically impossible for attackers to crack passwords using GPU clusters or custom hardware.
2. **Hybrid Side-Channel Protection:** Combines the side-channel attack resistance of *Argon2i* with the GPU cracking resistance of *Argon2d*.
3. **256-bit Cryptographic Salt:** Every player receives a unique, high-entropy random salt generated with `SecureRandom`.

---

## ⚡ Transparent Dynamic Hash Upgrades

When migrating legacy databases from AuthMe or nLogin containing SHA256 or BCrypt hashes:
1. The player joins and types their existing password with `/login <password>`.
2. SmartLogin verifies the password using the legacy source algorithm.
3. Upon successful verification, **SmartLogin immediately generates a new Argon2id hash** and updates the database automatically and silently.
4. Your entire server password database modernizes itself naturally as players log in.

---

## 📊 Speed Benchmark (`/smartlogin benchmark`)

SmartLogin includes a built-in CPU benchmark tool:
```bash
/smartlogin benchmark
```
*Sample benchmark results on a modern CPU:*
- **Argon2id (64MB RAM, 3 iterations):** ~8.4 ms (calculated asynchronously, 0.00% TPS impact).
- **PBKDF2-SHA512 (65,536 iterations):** ~4.2 ms.
- **BCrypt (Cost 12):** ~12.1 ms.
- **SHA-256 (Salted):** ~0.05 ms.


---

<div align="center">
  <table width="100%" style="border: none; background: transparent;">
    <tr>
      <td align="left" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki/Configuration">
          <strong>◀ Previous Page</strong><br/>
          <sub>Configuration (YAML)</sub>
        </a>
      </td>
      <td align="center" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki">
          <strong>🏠 Wiki Index</strong><br/>
          <sub>Main Documentation</sub>
        </a>
      </td>
      <td align="right" style="border: none;">
        <a href="https://github.com/dr8553097-sudo/SmartLogin/wiki/Two-Factor-Authentication">
          <strong>Next Page ▶</strong><br/>
          <sub>2FA Suite & QR Maps</sub>
        </a>
      </td>
    </tr>
  </table>
</div>
