---
titulo: "Ledger confirma el fallo de las direcciones Taproot y lo extiende a siete aplicaciones más"
descripcion: "Ledger confirma el fallo de firma en Bitcoin Taproot y detecta el mismo problema en siete apps. Hay parches y, en algunos casos, hay que mover los fondos."
fecha: 2026-12-12
fuentes:
  - title: "The Block: Ledger confirms Bitcoin app flaw, BitGo CEO on a Satoshi coin dump, and more"
    url: "https://www.theblock.co/newsletters/the-daily/2026-12-12-ledger-confirms-bitcoin-app-flaw-bitgo-ceo-a-satoshi-coin-dump-more-crypto-news-455016"
  - title: "crypto.news: Ledger finds seven more apps at risk after Bitcoin security alert"
    url: "https://crypto.news/ledger-security-flaw-seven-crypto-wallet-apps/"
  - title: "CriptoNoticias: Ledger confirma fallas en siete aplicaciones adicionales de sus dispositivos"
    url: "https://www.criptonoticias.com/seguridad-bitcoin/ledger-confirma-fallas-siete-aplicaciones-adicionales-dispositivos/"
relacionados:
  - title: "Seguridad en criptomonedas: cómo proteger tus fondos paso a paso"
    href: "/aprende/seguridad-cripto"
  - title: "Seed phrase: qué es y cómo guardarla"
    href: "/academia/seed-phrase"
  - title: "Qué hacer en la declaración si te estafan o te hackean"
    href: "/respuestas/declarar-estafa-o-hackeo"
---
Ledger ha confirmado el fallo que un desarrollador denunció esta semana en las direcciones Bitcoin Taproot y, el 11 de diciembre de 2026, ha anunciado que su investigación ha terminado: el mismo problema afecta a siete aplicaciones más de sus dispositivos. La empresa asegura que ya hay correcciones disponibles. En algunos casos, actualizar no basta y hay que mover los fondos.

## Qué ha pasado

Hace un día publicábamos el aviso de Robert Clarke sobre las Ledger con software anterior a la versión 2.6.0, que Ledger todavía no había confirmado. Ya lo ha hecho. Según el resumen de The Block del 12 de diciembre, Ledger reconoce un fallo en versiones antiguas de su aplicación de Bitcoin y pide a quienes hayan enviado bitcoin desde direcciones Taproot (las que empiezan por «bc1p») con una versión anterior a la 2.6.0 que consideren en riesgo toda esa cuenta y muevan sus fondos.

Según los medios consultados, Ledger precisa qué no está afectado: las cuentas Taproot que solo han recibido bitcoin, las cuentas legacy, SegWit anidado y SegWit nativo, y las frases de recuperación. The Block añade que Galaxy Research estimó una exposición potencial de unos 1.211 BTC, un 0,006 % del suministro de bitcoin.

Después de ese primer aviso, la investigación de Ledger encontró la causa de fondo, que no era exclusiva de Bitcoin. Según crypto.news y CriptoNoticias, el problema está en una función del SDK de Ledger (el kit de desarrollo que usan sus aplicaciones) que genera valores aleatorios necesarios para firmar ciertas transacciones. Esos valores no estaban repartidos de forma perfectamente uniforme. El sesgo era pequeño, pero si se reúnen suficientes firmas hechas con la misma clave, un atacante podría llegar a recuperarla. Ledger descarta que el fallo esté en el generador de números aleatorios del chip de seguridad del dispositivo, y las frases de recuperación de 24 palabras no se ven afectadas.

Las siete aplicaciones con el mismo problema son Kaspa, Qtum, Acre, Babylon Vault, Core, Hashi y Solar. crypto.news recoge las versiones de sistema con la corrección: Stax 1.11.2, Flex y Nano S Plus 1.7.2, Nano Gen5 1.2.2 y Nano X 2.8.2; en la Nano S, las apps corregidas llegan con Ledger OS 2.1.0. Ledger ha dicho que publicará un informe técnico detallado cuando lo termine. Los medios señalan también que el fallo está en las aplicaciones de Ledger, no en las redes de esas criptomonedas.

## Qué significa para ti si vives en España

Lo primero es saber si te toca. Si usas una Ledger solo con direcciones Bitcoin que empiezan por «bc1q», «1» o «3», o con Taproot únicamente para recibir, Ledger dice que no estás entre los afectados. Si has enviado bitcoin desde una dirección Taproot con una versión antigua, o has firmado muchas veces con alguna de las siete apps, el aviso sí te concierne.

Según crypto.news, Ledger pide actualizar el sistema desde Ledger Wallet, reinstalar las apps afectadas y comprobar que están en su última versión. Quien haya firmado repetidamente desde la misma dirección debe trasladar después sus fondos a una cuenta nueva. En Bitcoin, la recomendación es una cartera con una frase de recuperación recién generada, una cuenta separada o una dirección SegWit nativa; crear otra dirección dentro de la misma cuenta Taproot no sirve. Si tienes una Nano S, el consejo es mover cuanto antes los fondos Taproot a una cuenta SegWit nativa (bc1q) con una comisión suficiente.

Ten cuidado con los falsos parches. Cada alerta de seguridad atrae mensajes fraudulentos que simulan ser de Ledger. La empresa recuerda que las actualizaciones legítimas se distribuyen solo a través de Ledger Wallet y que nunca pedirá tu frase de recuperación por mensaje privado ni enviará enlaces externos para actualizar. Si te piden las 24 palabras, es una estafa.

En cuanto a Hacienda, esta noticia no cambia ninguna obligación. Mover tus propios fondos de una dirección a otra tuya no es una venta, aunque conviene guardar un registro de las operaciones por si lo necesitas más adelante. Si alguien llegara a vaciarte una cuenta, la respuesta enlazada más abajo explica cómo se trata la pérdida en la declaración.

## Para entenderlo

- [Seguridad en criptomonedas: cómo proteger tus fondos paso a paso](/aprende/seguridad-cripto): repasa las buenas prácticas de una cartera, como actualizar el dispositivo solo desde fuentes oficiales.
- [Seed phrase: qué es y cómo guardarla](/academia/seed-phrase): explica qué es la frase de recuperación y por qué nadie debe pedírtela nunca.
- [Qué hacer en la declaración si te estafan o te hackean](/respuestas/declarar-estafa-o-hackeo): aclara cómo se refleja una pérdida por robo ante Hacienda.
