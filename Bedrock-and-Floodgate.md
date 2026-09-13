# 📱 Compatibilidad Nativa con Bedrock (GeyserMC & Floodgate)

SmartLogin fue diseñado desde el primer día pensando en la paridad absoluta entre **Java Edition** y **Bedrock Edition**.

---

## 🎮 Características para Jugadores Bedrock

### 1. Teclado Táctil PinPad GUI
Los jugadores de consolas (PlayStation, Xbox, Nintendo Switch) y móviles (iOS / Android) no tienen que lidiar con el teclado virtual del chat de Minecraft:
- Al entrar, se abre automáticamente un **formulario nativo (Bedrock Form)** o un menú interactivo de 9 dígitos.
- El jugador pulsa su PIN o contraseña directamente en pantalla.

### 2. Auto-Login Seguro con Floodgate API
Si el servidor cuenta con **Floodgate**:
- SmartLogin verifica criptográficamente el **XUID** de la cuenta de Microsoft/Xbox Live del jugador Bedrock.
- El jugador entra directamente al mundo sin tener que escribir ninguna contraseña.

### 3. Blindaje Anti-Suplantación (Anti-Spoofing)
- Un jugador No-Premium en cliente Java no puede entrar con un nombre como `.Notch` o `*Notch` para saltarse el login.
- SmartLogin valida mediante reflection en la API de Floodgate que la conexión provenga genuinamente del puente Bedrock.
