# ¿Es una estafa este mensaje?

Herramienta web gratuita, en español, pensada para personas mayores que usan WhatsApp, SMS o correo y reciben mensajes sospechosos.

## Qué hace

Te dice si un mensaje es una estafa **antes de que abras ningún enlace**.

Solo tienes que copiar el mensaje entero, pegarlo en la herramienta y pulsar el botón verde grande. El resultado es muy simple, en letras gigantes:

- 🔴 **PELIGRO** — No abras ningún enlace. Borra el mensaje.
- 🟠 **CUIDADO** — No abras ningún enlace hasta estar seguro. Pregunta a un familiar.
- 🟢 **PARECE SEGURO** — No se ve nada raro, pero sigue sin abrir enlaces que no esperabas.

Además te explica cada señal que ha encontrado con una frase sencilla, por ejemplo: *"Este mensaje te mete prisa: eso es típico de estafa"*.

## También comprueba los enlaces del mensaje

Si el mensaje trae un enlace, la herramienta **lo comprueba sin abrirlo**: lo lee solo como texto y te muestra, en una tarjeta aparte, a qué web lleva de verdad, si es peligrosa o sospechosa y por qué (por ejemplo, si imita a Correos pero no lleva a correos.es, o si es un enlace acortado que esconde su destino). Cada enlace tiene además un botón **"Comprobar este enlace en detalle"**, que lo analiza a fondo en la herramienta hermana [Comprueba-enlace-phishing](https://nervi0z.github.io/Comprueba-enlace-phishing/). La herramienta **nunca abre el enlace**: abrirlo sería visitar la página de la estafa, y eso es justo lo que hay que evitar.

## Cómo se usa (paso a paso)

1. Cuando te llegue un mensaje raro por WhatsApp, SMS o correo, **no abras ningún enlace** ni contestes.
2. Mantén pulsado el mensaje y toca **Copiar** (o **Reenviar** para guardarlo).
3. Abre esta herramienta y toca el botón **PEGAR EL MENSAJE**. Si no funciona, mantén pulsado el cuadro de texto y toca **Pegar**.
4. Toca el botón verde enorme **COMPROBAR SI ES UNA ESTAFA**.
5. Lee el resultado gigante y sigue los consejos. Si dice PELIGRO o CUIDADO, borra el mensaje.

## Qué detecta

- **Enlaces acortados** (bit.ly, tinyurl, t.co, etc.): no se ve a dónde llevan.
- **Enlaces sin seguridad** (http en vez de https).
- **Enlaces con números en vez de nombre de web** o con una `@` dentro: trucos para esconder la web verdadera.
- **Terminaciones de web raras** (.xyz, .top, .click, .ru, etc.).
- **Marcas imitadas**: dice ser de Correos, SEUR, MRW, DHL, BBVA, Santander, CaixaBank, ING, Hacienda, la DGT, Amazon, PayPal, Netflix, Bizum, la Seguridad Social, Iberdrola o Endesa, pero el enlace **no** lleva a su página oficial.
- **Palabras que meten prisa**: "urgente", "bloqueada", "caducará", "multa", "reembolso", "verifica ahora", "último aviso"...
- **Peticiones de datos o dinero**: contraseñas, PIN, códigos, tarjetas, IBAN, DNI o pagos.
- **Números de teléfono sospechosos** a los que te pide llamar o escribir.
- **Frases raras o mal escritas**, muchas exclamaciones o TODO EN MAYÚSCULAS para asustarte.

Cada señal suma puntos de riesgo del 0 al 10. A partir de 6 es PELIGRO y a partir de 3 es CUIDADO.

## Probarla con ejemplos

La página trae tres botones de ejemplo para probar con un toque:

1. 📦 **Mensaje de paquetería** — una estafa típica de Correos.
2. 🏦 **Mensaje de un banco** — un banco falso que pide la contraseña.
3. ✅ **Mensaje normal y seguro** — un recordatorio de cita médica sin nada raro.

## ¿Tienes dudas? Llama gratis al 017

Si el resultado es **PELIGRO** o **CUIDADO**, o tienes cualquier duda, la herramienta muestra un botón enorme **"¿TIENES DUDAS? LLAMA GRATIS AL 017"**. Al pulsarlo marca directamente al 017.

Es la **línea de ayuda en ciberseguridad del INCIBE. Gratis y confidencial, todos los días de 8:00 a 23:00. Te ayudan con cualquier duda.**

Ese botón también está siempre visible, más pequeño, al pie de la página.

## Compartirla por WhatsApp

La herramienta tiene un botón grande **COMPARTIR POR WHATSAPP** que abre WhatsApp con el enlace listo para enviar a tus contactos y grupos. Así la puede usar toda la familia.

## Privacidad y seguridad

- **Todo se analiza en tu móvil o en tu ordenador.** Nada de lo que pegas se envía a ningún servidor.
- **La herramienta NUNCA abre los enlaces del mensaje.** Solo los lee como texto para comprobarlos.
- No pide registro, no guarda nada y no tiene anuncios.
- Funciona con un solo archivo (`index.html`), sin dependencias externas. Se puede abrir directamente en el navegador.

## Autor

Miguel Alameda (Nervi0z) — Licencia MIT.
