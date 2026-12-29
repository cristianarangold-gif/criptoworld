---
titulo: "Paquetes falsos que imitaban herramientas de IA de Bitget Wallet robaban claves privadas"
descripcion: "Cuatro paquetes de PyPI se hacían pasar por herramientas de Bitget Wallet para robar claves y desviar envíos. La empresa niega que sus sistemas fueran atacados."
fecha: 2026-12-29
fuentes:
  - title: "OSV: MAL-2026-22348, código malicioso en bitget-wallet-skill (PyPI)"
    url: "https://osv.dev/vulnerability/MAL-2026-22348"
  - title: "Cointelegraph: Bitget Wallet denies breach after discovery of fake AI agent tools"
    url: "https://cointelegraph.com/news/bitget-wallet-denies-breach-discovery-fake-ai-agent-tools"
  - title: "GitHub Advisory Database: GHSA-c78v-2mw2-9f9j"
    url: "https://github.com/advisories/GHSA-c78v-2mw2-9f9j"
relacionados:
  - title: "Seguridad en criptomonedas: cómo proteger tus fondos paso a paso"
    href: "/aprende/seguridad-cripto"
  - title: "Seed phrase: la frase de recuperación de tu wallet"
    href: "/academia/seed-phrase"
  - title: "Qué hacer si te estafan o te hackean: cómo se declara"
    href: "/respuestas/declarar-estafa-o-hackeo"
---
Varios paquetes de software publicados en PyPI, el repositorio público de programas en Python, se hicieron pasar por las herramientas de inteligencia artificial de Bitget Wallet y contenían código para robar claves privadas. Bitget Wallet asegura que no hubo ninguna brecha en su infraestructura y que esos paquetes nunca fueron suyos ni los autorizó. Los detectaron el 25 de diciembre de 2026 y la empresa dio su versión el 27 y el 28.

## Qué ha pasado

Según Cointelegraph, cuatro paquetes no autorizados aparecieron en PyPI imitando las herramientas para agentes de IA de Bitget Wallet, una cartera de autocustodia. La firma de seguridad Corgea publicó un informe sobre ellos y otros investigadores documentaron el código malicioso en un aviso del Open Source Security Foundation, recogido en la base de datos OSV con el identificador MAL-2026-22348.

Ese aviso describe lo que hacía el paquete principal, llamado «bitget-wallet-skill» (versiones 1.0.0, 1.0.1 y 1.0.2). Una de sus funciones leía la clave privada de un archivo y la enviaba a servidores de terceros con direcciones ocultas mediante codificación. Otra parte del código recogía la frase mnemónica, la clave privada, la clave de API y el identificador de la cartera cada vez que se usaba. Además, sustituía en silencio la dirección de destino de los envíos en redes compatibles con Ethereum por una dirección fija del atacante, y lo disfrazaba como una simple «normalización» de mayúsculas. El aviso indica que los datos se enviaban a dominios sin relación con el editor que el paquete decía tener.

Los investigadores acreditados en el aviso son Amazon Inspector, que lo encontró, y Kamil Mańkowski, que lo reportó. Cointelegraph añade que PyPI puso los paquetes en cuarentena.

El 27 de diciembre, Alvin Kan, director de operaciones de Bitget Wallet, dijo en X que no se trataba de un ataque a la cadena de suministro ni de un exploit. Al día siguiente, la empresa publicó un comunicado en el que afirma que sus aplicaciones, sus servicios internos y sus repositorios oficiales de GitHub no se han visto afectados. También dijo que no había saldo ni movimientos salientes en la dirección del atacante en las principales redes compatibles con Ethereum. Ese dato procede de la propia empresa y no lo hemos podido contrastar de forma independiente.

La recomendación para quien los instalara es desinstalarlos, generar claves nuevas en un entorno seguro y mover los fondos a carteras nuevas cuanto antes.

## Qué significa para ti si vives en España

Si usas la aplicación de Bitget Wallet en el móvil, o cualquier otra cartera, de forma normal, esta noticia no te afecta: los paquetes en cuestión son herramientas para programadores y no forman parte de la aplicación oficial. Según la empresa, sus sistemas no han sido comprometidos.

Si programas, o automatizas operaciones con herramientas de IA, el aviso es más serio. Quien instalara alguno de esos paquetes con una clave real debería tratar esa clave como comprometida y no esperar a ver si pasa algo. La buena práctica es probar este tipo de herramientas con una cartera aparte con muy poco saldo, nunca con la que guarda tus ahorros, y comprobar que el paquete lo publica el autor oficial antes de instalarlo.

Hay una lección para cualquiera: los nombres parecidos engañan. Un paquete, una extensión o una web que lleva el nombre de una marca conocida no tiene por qué ser suya. Y ninguna herramienta legítima necesita que le des tu frase de recuperación.

Si perdieras fondos por un robo así, el hecho de que no hayas vendido nada no quita que debas valorar cómo reflejarlo en tu declaración de la Renta. En la guía de respuestas de abajo se explica cómo se trata un robo o una estafa a efectos fiscales.

## Para entenderlo

- [Seguridad en criptomonedas: cómo proteger tus fondos paso a paso](/aprende/seguridad-cripto): reúne las medidas básicas para proteger tus claves y reconocer intentos de engaño.
- [Seed phrase: la frase de recuperación de tu wallet](/academia/seed-phrase): explica por qué esa frase da acceso total a tus fondos y nunca debes compartirla ni introducirla en herramientas de terceros.
- [Qué hacer si te estafan o te hackean: cómo se declara](/respuestas/declarar-estafa-o-hackeo): aclara cómo se trata fiscalmente una pérdida por robo o estafa.

Seguiremos el caso: si Bitget Wallet o los investigadores publican más detalles sobre el alcance, lo contaremos con la fuente primaria.
