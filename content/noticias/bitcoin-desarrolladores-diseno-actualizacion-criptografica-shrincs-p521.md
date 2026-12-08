---
titulo: "Diez desarrolladores de Bitcoin presentan un diseño para migrar la criptografía de la red, aún sin fecha ni BIP"
descripcion: "Un grupo de desarrolladores propone un nuevo tipo de salida con firmas SHRINCS y P-521 por la pérdida de confianza en secp256k1. Es solo un borrador de diseño."
fecha: 2026-12-08
fuentes:
  - title: "Delving Bitcoin: Design for a Bitcoin cryptography upgrade (AntoineP, 7 de diciembre de 2026)"
    url: "https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338"
  - title: "The Block: Bitcoin developers detail post-quantum upgrade as industry giants pledge support (8 de diciembre de 2026)"
    url: "https://www.theblock.co/news/ecosystems/2026-12-08-bitcoin-developers-post-quantum-upgrade-proposal-451186"
  - title: "Cointelegraph: Bitcoin devs pitch high-level design for upgrading Bitcoin's cryptography (8 de diciembre de 2026)"
    url: "https://cointelegraph.com/news/bitcoin-devs-pitch-high-level-design-for-upgrading-bitcoins-cryptography"
relacionados:
  - title: "Clave pública en el glosario"
    href: "/glosario#clave-publica"
  - title: "Bitcoin: qué es y cómo funciona"
    href: "/academia/bitcoin"
  - title: "Seguridad en criptomonedas: cómo proteger tus fondos paso a paso"
    href: "/aprende/seguridad-cripto"
---
Un grupo de diez desarrolladores de Bitcoin publicó el 7 de diciembre de 2026 en el foro técnico Delving Bitcoin un diseño para actualizar la criptografía de la red. Lo presenta Antoine Poinsot y propone un nuevo tipo de salida que no usaría la curva actual de Bitcoin, secp256k1. Es una propuesta de diseño: todavía no hay un BIP con número, código ni fecha de activación.

## Qué ha pasado

Según el propio post, el motivo es una supuesta ruptura criptoanalítica reciente que, a juicio de los autores, erosiona la confianza en el problema matemático en el que se apoya secp256k1, la curva con la que hoy se firman las transacciones de Bitcoin. Los autores no aportan en el texto detalles de esa ruptura. El 2 de diciembre, la CISA, la NSA y la ONCD de EE. UU. habían avisado de que avances de la IA afectan a parte de la criptografía en uso, sin amenaza inmediata, como contamos en [una noticia anterior](/noticias/nsa-cisa-ia-criptografia-bitcoin-cuantica).

El diseño se basa en un tipo de salida llamado P2MR, que compromete la raíz de un árbol de scripts parecido al de Taproot, pero sin la clave interna de secp256k1. Cada salida podría incluir dos tipos de «hojas» de gasto. Las hojas poscuánticas usarían firmas SHRINCS, un esquema basado solo en la función hash SHA-256, o bien una combinación de SHRINCS y P-521, donde se exigirían las dos firmas. Las hojas de curva elíptica usarían solo P-521, una curva estandarizada más grande que secp256k1.

Según el post, SHRINCS es la base de seguridad a largo plazo, y P-521 se incluye para facilitar la adopción: conserva propiedades de las curvas elípticas, como firmas pequeñas y la derivación de claves que usan las wallets. El documento indica que las firmas SHRINCS ocupan hasta 5.777 bytes, o 548 bytes en una variante optimizada para quien gestiona bien el estado de la firma. Como referencia, una firma Schnorr de Bitcoin ocupa 64 bytes, según los medios que lo han recogido.

El diseño añade además un mecanismo llamado «tripwire». Es una regla de consenso que dejaría fijada la expectativa de desactivar las rutas que dependan solo de P-521 si esa curva llegara a romperse. Los autores aclaran que no es una medida de seguridad por sí misma, sino un incentivo para que futuras migraciones no obliguen a confiscar fondos. Para ello, las wallets deberían ofrecer siempre una vía de gasto con SHRINCS.

Los autores avisan de lo que el diseño no resuelve: no toma postura sobre «congelar» o quemar monedas vulnerables y no desactiva las salidas actuales. El post anuncia que se trabaja en borradores de BIP con código, sin plazos. La propuesta enlaza con dos BIP ya existentes, el 360, que define P2MR, y el 361, que plantea retirar por fases las firmas vulnerables.

Según The Block, el Bitcoin Security Consortium, en el que figuran BlackRock, Fidelity Digital Assets, Coinbase y Strategy, prometió el 7 de diciembre apoyar el trabajo y priorizar las firmas poscuánticas. En los comentarios del foro hay críticas: piden pruebas públicas de la ruptura, discuten que se excluya secp256k1, cuestionan lo poco analizado que está SHRINCS y señalan que P-521 exigiría código nuevo de consenso.

## Qué significa para ti si vives en España

Hoy no cambia nada en la práctica. No hay ninguna actualización activada ni ningún BIP aprobado, así que no tienes que mover fondos, cambiar de wallet ni hacer ninguna gestión. Tampoco cambia nada en cómo declaras tus criptomonedas en la Renta.

Si compras en un exchange autorizado en España, cualquier migración técnica sería cosa de la plataforma y de los desarrolladores. Si guardas tus propios fondos, lo que sí te toca es seguir al día con tu wallet: si algún día se activa un tipo de salida nuevo, tu software tendrá que admitirlo, y será el fabricante quien lo comunique por sus canales oficiales.

Aprovecha para ponerte en guardia frente a las estafas. Cada vez que se habla de amenazas criptográficas aparecen mensajes que ofrecen «migrar tus bitcoin a una wallet resistente» o que piden tu frase semilla. Ninguna actualización legítima de Bitcoin, de un exchange o de una wallet te pide esas 12 o 24 palabras.

Y separa lo que se sabe de lo que no. Se sabe que diez desarrolladores han publicado un diseño y que varias empresas lo apoyan. No se sabe si se aprobará tal cual, cuándo ni qué ruptura concreta lo motiva. Cualquier fecha que veas en redes es, por ahora, especulación.

## Para entenderlo

- [Clave pública en el glosario](/glosario#clave-publica): explica qué es la clave que revela una transacción al gastar y por qué importa en este debate.
- [Bitcoin: qué es y cómo funciona](/academia/bitcoin): da el contexto de la red y de cómo se firman las transacciones.
- [Seguridad en criptomonedas: cómo proteger tus fondos paso a paso](/aprende/seguridad-cripto): recoge hábitos útiles, como no compartir nunca tu frase semilla, frente a las estafas que acompañan a estas noticias.
