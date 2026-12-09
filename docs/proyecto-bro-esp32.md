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

---

## Versión 2: "reloj Bro" (evaluada el 6 dic 2026)

Idea: un reloj propio con Claude adentro que registre, haga reportes, hable, recuerde cosas y funcione como manager y cuidador.

### ¿Se puede con un ESP32 tipo Waveshare ESP32-S3 1.75" AMOLED redondo?
Esa placa cuesta ~313 mil COP en Mercado Libre (~35-45 USD en AliExpress). Trae pantalla táctil AMOLED, micrófono, parlante, IMU (sirve para pasos), RTC y batería pequeña.

**Lo que SÍ puede hacer bien:**
- Hablar contigo, recordatorios, mostrar resúmenes y reportes del día.
- Registrar por voz ("Bro, me tomé un vaso de agua").
- Contar pasos con la IMU (aproximado).

**Lo que NO puede igualar a un Galaxy Watch:**
- Sensores médicos: no tiene pulso, SpO2, ECG, presión ni temperatura. Se le puede pegar un sensor MAX30102, pero es impreciso y no es médico.
- Batería: con WiFi y micrófono dura horas, no días.
- Sin conexión propia: depende del WiFi o del hotspot del celular.
- Grosor y comodidad: es más un "gadget de escritorio o de bolsillo" que un reloj de verdad.

### Camino recomendado (realista)
1. **Galaxy Watch6/7 para los sensores** (sueño, pasos, pulso) → Samsung Health → Health Connect en el S25+.
2. **Backend propio de Bro** (Python): perfil, memoria, registro de la app, recordatorios y reportes, con Claude por API.
3. **Interfaces que hablan con ese backend:**
   - App o tile en **Wear OS** (Kotlin) en el Galaxy Watch. Es la forma más cercana a "tener a Bro nativo en el reloj".
   - El **ESP32** como Bro de escritorio con ojos y voz (versión 1).
   - La app web actual.

### "Leer los otros chats"
Las conversaciones de claude.ai no se pueden leer por la API. La memoria de Bro tendría que vivir en el backend: perfil, notas, registro diario y resúmenes que tú le pases. Se puede hacer bien, pero es memoria propia, no los chats de la app.

### Costo de la API (precios Anthropic, dic 2026, USD por millón de tokens)
| Modelo | Entrada | Salida | Entrada en caché |
|---|---|---|---|
| Claude Opus 5.5 | $4 | $20 | $0.20 |
| Claude Sonnet 5.5 | $2 | $10 | $0.10 |
| Claude Haiku 5.5 | $0.10 | $0.50 | - |

**Estimación para "Bro asistente" (charla corta: ~8k tokens de contexto en caché + ~300 de respuesta):**
- Con Sonnet 5.5: ~0.006 USD por interacción.
- Con Opus 5.5: ~0.012 USD por interacción.

| Uso | Interacciones/día | Sonnet 5.5 | Opus 5.5 |
|---|---|---|---|
| Ligero | 20 | ~4 USD/mes | ~8 USD/mes |
| Normal | 50 + 1 reporte diario | ~12-15 USD/mes | ~25-30 USD/mes |
| Intenso | 150 + reportes | ~35-45 USD/mes | ~70-90 USD/mes |
| Agente que programa (estilo Claude Code) | horas al día | 100s USD/mes | 100s USD/mes |

- **Voz:** pasar voz a texto y texto a voz (ElevenLabs u otro) suma aparte, ~5-22 USD/mes según el plan.
- **Cómo funciona:** en console.anthropic.com se crea la cuenta, se cargan créditos prepagados (desde ~5 USD), se genera la API key y se ponen límites de gasto. Es independiente del plan Max.
- **Truco para ahorrar:** usar Haiku 5.5 para lo rutinario (registrar agua o comida) y Sonnet u Opus solo para reportes y consejos. Así baja a ~3-8 USD/mes.

---

## Proyecto 0: pecera holográfica con ESP32 (guardado el 9 dic 2026)

Es un proyecto de calentamiento, más fácil que el "Bro" con voz. Está inspirado en un reel de un maker ("POV: you give your fish a new tank").

### Cómo funciona
1. **El pez viaja en una plaquita:** una LILYGO T-Display S3 (ESP32-S3 con pantalla a color de 1,9"). El pez es arte ASCII animado (`><((°>`), y también salen burbujas y algas.
2. **La pecera es un truco óptico ("fantasma de Pepper"):**
   - Dentro de la base hay otra pantalla mirando hacia arriba.
   - Encima va un bloque de acrílico transparente con una lámina o vidrio a 45° que refleja esa pantalla.
   - Con fondo negro, solo se ve el pez brillante "flotando" dentro del bloque.
3. **Transferencia del pez:** al conectar la plaquita a la base (USB-C), o al acercarla por WiFi con **ESP-NOW**, una placa borra el pez y la otra lo dibuja. Así parece que el pez se pasa de tanque.
4. **Comida (opcional):** una tarjetica con pantalla **e-ink** ("FISH FOOD") y su propio ESP32. Al acercarla, manda la señal, caen hojuelas y el pez come y engorda si se le da mucho.

### Partes (precios aproximados en COP, sin verificar)

| Parte | Precio |
|---|---|
| 2× LILYGO T-Display S3, o 1 T-Display + 1 pantalla para la base | ~80-100k c/u |
| Bloque/cubo de acrílico transparente + lámina beam-splitter (o acrílico cortado a 45°) | ~20-40k |
| Pantalla e-ink pequeña + ESP32 para la "comida" (opcional) | ~80-120k |
| Caja/base impresa en 3D, o cartón/MDF | ~0-40k |
| Cable USB-C de datos | ~10k |
| **Total** | **~200-350k** |

### Software
- Arduino IDE o PlatformIO, con la librería **TFT_eSPI** o **LovyanGFX** para las pantallas.
- Animación: un pez en texto que se mueve, burbujas que suben y algas que se mecen. Va en **fondo negro puro** para que el efecto holograma funcione.
- Comunicación: **ESP-NOW** entre placas (no necesita router), o serial por USB.
- E-ink: librería **GxEPD2**.

### Etapas
1. Prender una T-Display S3 y dibujar el pez moviéndose.
2. Armar el bloque de acrílico a 45° sobre la pantalla y probar el efecto holograma.
3. Pasar el pez de una placa a la otra con ESP-NOW.
4. Agregar la tarjeta e-ink de comida.
5. **Conexión con Bro:** el pez muestra el agua del día, se pone feliz si cumples la meta o te recuerda los suplementos en la noche, leyendo los datos desde el backend.

### Por qué empezar por aquí
Enseña lo básico (pantallas, ESP32, comunicación entre placas y un poco de óptica) sin micrófono, sin API y sin costos mensuales. Queda algo bonito para el escritorio, y es la base para el "Bro" de escritorio después.
