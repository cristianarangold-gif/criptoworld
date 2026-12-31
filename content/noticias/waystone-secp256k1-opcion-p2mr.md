---
titulo: "Waystone, la propuesta para Bitcoin, admite ahora secp256k1 como opción tras las críticas"
descripcion: "La revisión de Waystone, un nuevo tipo de salida para Bitcoin, añade la curva secp256k1 como opción. Es un borrador: no hay activación ni calendario."
fecha: 2026-12-31
fuentes:
  - title: "Delving Bitcoin: Waystone updates (MattCorallo, 30 de diciembre de 2026)"
    url: "https://delvingbitcoin.org/t/waystone-updates/4108"
  - title: "Cointelegraph: Bitcoin dev stands by Waystone compromise despite NSA warning (31 de diciembre de 2026)"
    url: "https://cointelegraph.com/news/bitcoin-dev-stands-by-waystone-compromise-despite-nsa-warning"
relacionados:
  - title: "Clave pública en el glosario"
    href: "/glosario#clave-publica"
  - title: "Bitcoin: qué es y cómo funciona"
    href: "/academia/bitcoin"
  - title: "Seguridad en criptomonedas: cómo proteger tus fondos paso a paso"
    href: "/aprende/seguridad-cripto"
---
El desarrollador Matt Corallo publicó el 30 de diciembre de 2026 en el foro técnico Delving Bitcoin una revisión de Waystone, una propuesta para añadir a Bitcoin un nuevo tipo de salida pensado para resistir posibles debilidades de la criptografía actual. El cambio principal es un compromiso: ahora se permite proteger fondos solo con secp256k1, la curva que Bitcoin usa hoy. Sigue siendo un borrador sin fecha de activación.

## Qué ha pasado

Según el propio post, la versión original de Waystone evitaba depender de secp256k1 e introducía esquemas criptográficos más conservadores. Esa exigencia no logró consenso. Los autores razonan que un cambio de consenso necesita un acuerdo amplio y que un tipo de salida que obligara a usar un esquema más fuerte en cada ruta de gasto no lo tendría. Por eso la revisión añade la opción de usar secp256k1 por sí sola dentro de Waystone, algo que la versión anterior excluía.

El texto aclara que los autores recomiendan, sin imponerlo, que las wallets usen criptografía con más margen de seguridad. Tampoco se congelarán monedas ni se prohibirán transacciones. Para el trabajo técnico se han abierto tres borradores de BIP (las propuestas formales de mejora de Bitcoin) como pull requests en el repositorio BitcoinWaystone/bips: Wayscript, Waystone y las firmas Schnorr para secp521r1. El post no menciona calendario de activación y, según se lee en el hilo, hay desarrolladores que apoyan la revisión y otros que siguen en desacuerdo. Una de las alternativas en discusión es Hashstone, una propuesta rival nacida de las críticas a la versión anterior de Waystone.

En un comentario posterior, Corallo distingue dos cosas. Apoya incluir la opción solo con secp256k1 en el tipo de salida, pero sigue opinando que sería un error desarrollar hoy wallets nuevas que aseguren monedas únicamente con curvas elípticas de 256 bits. Escribe que siempre ha trabajado asumiendo que esa criptografía «ha sido debilitada materialmente», y plantea como hipótesis condicional, no confirmada, que si la seguridad real estuviera en el rango de 80 a 90 bits ninguna wallet razonable ofrecería secp256k1 en solitario.

Cointelegraph relaciona el debate con la advertencia de cinco agencias de EE. UU., entre ellas la NSA, que pidieron una transición rápida desde ciertas curvas elípticas, distintas de P-384 y P-521. Según el medio, secp256k1 entra en esa categoría general aunque no se nombra de forma explícita. Corallo afirma que el aviso reforzó sus preocupaciones, pero no cambió su postura.

## Qué significa para ti si vives en España

En la práctica, hoy no cambia nada. No hay ninguna actualización activada, no tienes que mover fondos ni cambiar de wallet, y tampoco cambia cómo declaras tus criptomonedas en la Renta.

Si guardas tus bitcoins en un exchange autorizado en España, cualquier migración técnica futura la gestionaría la plataforma. Si usas autocustodia, lo útil es mantener actualizado el software de tu wallet y fiarte solo de los canales oficiales de su fabricante: si algún día se activa un tipo de salida nuevo, será ese software el que tenga que admitirlo. Y, como siempre, desconfía de quien te escriba diciendo que debes «migrar tus fondos» por este debate: es un patrón típico de estafa.

## Para entenderlo

- [Clave pública](/glosario#clave-publica): la curva elíptica es el método matemático que une tu clave pública con tu clave privada, y es lo que se discute aquí.
- [Bitcoin: qué es y cómo funciona](/academia/bitcoin): para ubicar cómo se firman las transacciones y por qué cambiar las reglas de la red exige tanto consenso.
- [Seguridad en criptomonedas](/aprende/seguridad-cripto): buenas prácticas de custodia que siguen siendo lo más importante, con o sin cambios en la criptografía.
