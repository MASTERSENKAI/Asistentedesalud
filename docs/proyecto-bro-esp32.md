# Proyecto pendiente: "Bro" de escritorio con ESP32

Estado: **en pausa**. Se arranca cuando haya plata y ganas. Precios aproximados de dic 2026 en COP; verificarlos antes de comprar.

## La idea
Un muñequito de escritorio con ojos animados en una pantalla redonda, micrófono y parlante. Tú le hablas, él te responde con voz.

El ESP32 **no piensa**: solo escucha, muestra los ojos y reproduce audio. El "cerebro" es un servidor que:
1. pasa la voz a texto,
2. le pregunta a Claude por API con la personalidad de Bro,
3. convierte la respuesta en voz (por ejemplo con ElevenLabs).

```
[Mic] -> ESP32 --WiFi--> Servidor (PC o nube)
                           |- Voz -> texto
                           |- Claude API (personalidad Bro)
                           '- Texto -> voz
[Parlante] <- ESP32 <------'
[Pantalla redonda: ojos (escuchando / pensando / feliz / dormido)]
```

## Lista de compras (camino recomendado: armarlo por piezas)

| Pieza | Para qué | Cant. | Precio aprox. COP (tienda en Colombia) |
|---|---|---|---|
| ESP32-S3 DevKitC-1 **N16R8** (16 MB flash, 8 MB PSRAM) | El cerebrito local. La PSRAM hace falta para el audio | **2** (una de repuesto) | 40-55 mil c/u |
| Micrófono I2S **INMP441** | Escuchar | 2 | 12-18 mil c/u |
| Amplificador I2S **MAX98357A** | Mover el parlante | 2 | 15-22 mil c/u |
| Parlante **4 Ω, 3 W**, de 40-50 mm | Hablar | 1-2 | 8-15 mil |
| Pantalla redonda **1.28" GC9A01** (240x240, SPI) | Los ojos | 1 | 30-45 mil |
| Protoboard grande + cables dupont (M-M y M-H) | Pruebas sin soldar | 1 kit | 15-25 mil |
| Cable USB-C **de datos** (no solo de carga) | Programar y alimentar | 1 | 10-15 mil |
| *(Opcional)* Batería LiPo 3.7 V 1000-2000 mAh + cargador TP4056 USB-C | Que sea inalámbrico | 1 | 30-45 mil |
| *(Opcional)* Carcasa impresa en 3D | El "cuerpo" del muñeco. La diseñas en Blender | 1 | 20-60 mil (impresión por encargo) |

**Total de piezas:** ~150-220 mil COP. Con batería y carcasa, ~220-320 mil.
En AliExpress sale ~40-50 % más barato, pero demora 2 a 4 semanas.

### Herramientas (una sola vez)
| Herramienta | Por qué | Precio aprox. |
|---|---|---|
| Cautín de 60 W con temperatura regulable + estaño 0.8 mm + pasta | El micrófono y el amplificador vienen con los pines sin soldar | 50-90 mil |
| Multímetro básico | Revisar voltajes y continuidad | 30-50 mil |
| Pinzas de punta y corta-frío | Manejar cables | 15-25 mil |

**Total de herramientas:** ~95-165 mil.

### Atajo sin soldar (más caro, menos personalizable)
- **ESP32-S3-BOX-3** (Espressif): ya trae mic, parlante, pantalla y carcasa. ~200-280 mil COP.
- **M5Stack Atom Echo**: muy barato (~70-90 mil), pero no tiene pantalla.

## Dónde comprar en Colombia
- Tiendas de electrónica: **Vistronica, Electronilab, Sigma Electrónica, Didácticas Electrónicas** (envían a Cali).
- **Mercado Libre**: revisar reputación y que diga "N16R8" exacto.
- **AliExpress**: lo más barato. Comprar del vendedor oficial "Espressif" o de tiendas con muchas ventas.

Consejo: compra **2 de cada módulo pequeño**. Son baratos y uno se quema fácil cuando estás aprendiendo.

## Software
- **Base open source:** el proyecto **xiaozhi-esp32** (GitHub). Ya hace exactamente esto: ojos, voz, wake word y servidor propio (`xiaozhi-esp32-server`). Soporta conectar diferentes LLM, entre ellos Claude por API. Es la forma más rápida.
- **Alternativa propia:** firmware en Arduino/ESP-IDF (C++) más un servidor en Python (FastAPI) que tú programas. Con Claude se puede escribir todo paso a paso.
- **Programar por USB:** el S3 tiene USB nativo. Lo conectas al PC y lo flasheas con Arduino IDE / PlatformIO / ESP-IDF. El monitor serial sirve para depurar.
- **Configuración remota:** sí se puede.
  - **OTA:** actualizar el firmware por WiFi sin cable.
  - **Portal web de configuración:** WiFiManager, para cambiar el WiFi o el servidor desde el celular.

## Costos mensuales (aparte del hardware)
- **Claude API:** se paga por uso y es **aparte de la suscripción de Claude**. Requiere una cuenta en console.anthropic.com con tarjeta. Uso personal ligero: unos pocos dólares al mes.
- **Voz (TTS):** ElevenLabs según el plan, o una voz gratuita/local.
- **Servidor:** gratis si corre en tu PC encendido. En la nube, ~5 USD/mes en un VPS pequeño.

## Ojo / límites honestos
- No sería "este mismo chat" con memoria automática. Para que sepa quién eres, el servidor tendría que leer un archivo de perfil y tu registro de la app. Eso es otra parte del proyecto: exponer los datos de la app al servidor de forma segura.
- **Privacidad:** el micrófono solo debe mandar audio después de la palabra clave o al tocar un botón. Los datos de salud se quedan en tu servidor.
- **Seguridad eléctrica:** una LiPo mal conectada se puede inflar. Siempre usar el módulo TP4056 con protección.

## Plan de pruebas (por etapas, sin afán)
1. **Hola mundo:** prender el LED de la placa por USB. Confirma que el cable, el driver y el IDE funcionan.
2. **Pantalla:** dibujar los ojos y animarlos (parpadeo).
3. **Parlante:** reproducir un tono o un audio.
4. **Micrófono:** grabar y ver el nivel de audio en el monitor serial.
5. **WiFi + servidor:** mandar audio, recibir respuesta y reproducirla.
6. **Personalidad Bro + OTA + carcasa.**

Cada etapa funciona sola antes de pasar a la siguiente.
