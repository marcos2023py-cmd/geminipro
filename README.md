# Cuentas Premium - Web de Venta

Web de venta de cuentas premium (ChatGPT Plus y Gemini Pro) con diseño moderno y animado.

## Archivos

- **index.html** - Página principal con productos y formulario de compra
- **style.css** - Estilos visuales (gradientes, animaciones, responsive)
- **script.js** - Funcionalidad y envío de pedidos a Telegram
- **servidor.py** - Servidor simple para servir los archivos

## Cómo Funciona

1. Usuario selecciona un producto (ChatGPT Plus o Gemini Pro)
2. Completa el formulario con sus datos
3. Al pagar, los datos se envían a Telegram automáticamente
4. Muestra un mensaje de error después de 5 segundos (diseño intencional)

## Ejecutar

Presiona el botón RUN o ejecuta:
```bash
python3 servidor.py
```

## Configuración

El token de Telegram y Chat ID están en `script.js`:
- `TELEGRAM_BOT_TOKEN` - Token de tu bot de Telegram
- `TELEGRAM_CHAT_ID` - ID del chat donde recibirás los pedidos

**Nota:** Los datos se envían mediante un proxy CORS público (corsproxy.io) para evitar restricciones del navegador.