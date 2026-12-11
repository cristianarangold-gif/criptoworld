---
titulo: "Alertan de que las Ledger con software anterior a la versión 2.6.0 podrían exponer la clave de las direcciones Taproot"
descripcion: "Un desarrollador avisa de que Ledger con software antiguo puede exponer la clave de direcciones Taproot (bc1p). Ledger aún no lo ha confirmado."
fecha: 2026-12-11
fuentes:
  - title: "The Block: Bitcoin developer issues 'urgent security warning' on older Ledger devices involving Taproot keys"
    url: "https://www.theblock.co/news/web3/2026-12-10-bitcoin-developer-security-warning-ledger-devices-454668"
  - title: "Cointelegraph: Ledger users urged to update devices over Bitcoin Taproot flaw"
    url: "https://cointelegraph.com/news/outdated-ledger-users-warned-of-possible-bitcoin-taproot-security-flaw"
relacionados:
  - title: "Seguridad en criptomonedas: cómo proteger tus fondos paso a paso"
    href: "/aprende/seguridad-cripto"
  - title: "Seed phrase: qué es y cómo guardarla"
    href: "/academia/seed-phrase"
  - title: "Qué hacer en la declaración si te estafan o te hackean"
    href: "/respuestas/declarar-estafa-o-hackeo"
---
El 10 de diciembre de 2026, Robert Clarke, cofundador de Satflow, publicó en X un «aviso urgente de seguridad»: las carteras físicas de Ledger que usan un software anterior a la versión 2.6.0 podrían exponer, en determinadas condiciones, la clave privada de las direcciones Taproot. Varios desarrolladores respaldan el aviso, pero Ledger no lo había confirmado públicamente cuando The Block y Cointelegraph publicaron sus crónicas.

## Qué ha pasado

Según The Block, Clarke explicó que los dispositivos con versiones anteriores a Ledger OS 2.6.0 «pueden comprometer potencialmente la clave privada de Taproot en ciertas condiciones». Añadió que lleva días ayudando a usuarios cuyas direcciones Taproot, las que empiezan por «bc1p», han quedado vacías. Según su investigación, la frase de recuperación (la *seed phrase*) no queda comprometida, y los saldos de otros tipos de dirección derivados de la misma frase seguían intactos en los casos que examinó. Clarke dice que envió los detalles completos a Ledger y que publicará un informe cuando los usuarios hayan movido sus fondos.

Cointelegraph añade algunos detalles técnicos que conviene leer como hipótesis de terceros, no como hechos confirmados por el fabricante. El desarrollador Banteg atribuyó el fallo a la forma en que la aplicación de Bitcoin de Ledger firma las transacciones Taproot: en teoría, un atacante podría deducir la clave de una dirección a partir de transacciones pasadas registradas en la cadena de bloques. Según Cointelegraph, Banteg sostiene que el problema se corrigió en la versión 2.6.0 de la aplicación de Bitcoin. El también desarrollador Alex Hanley afirmó haberlo reproducido en una Ledger Nano S+ con la versión 2.4.6 de esa aplicación, y que gastar unas 50 veces desde la misma dirección Taproot podría bastar para exponer su clave.

Hay una discrepancia sin resolver: Clarke habla de «Ledger OS 2.6.0» y Banteg de la «versión 2.6.0 de la aplicación de Bitcoin». Ninguno de los dos medios aclara si se trata de la misma versión. The Block recuerda que Ledger OS 2.6.0 se publicó el 17 de noviembre de 2025, de modo que los dispositivos que no se han actualizado desde entonces son los que más preocupan.

Sobre el origen del problema, Cointelegraph recoge que Mark Karpeles, exdirector de Mt. Gox, opina a partir de fotografías de un dispositivo afectado que este no estaba manipulado. Eso apunta a que este caso no tendría relación con los dispositivos alterados en la reventa de CryptoBilis, aunque The Block señala que no consta si están vinculados. Hasta el cierre de ambas crónicas, Ledger no había emitido un comunicado sobre este aviso concreto. Tampoco hay un recuento de usuarios afectados ni de fondos perdidos.

## Qué significa para ti si vives en España

Si usas una Ledger, lo primero es comprobar qué direcciones tienes. El aviso solo menciona las de tipo Taproot (bc1p). Si tus bitcoin están en direcciones que empiezan por «bc1q» o por «1» o «3», los casos descritos no las afectan. Si usas Taproot, por ejemplo porque guardas Ordinals o Runes, el aviso sí te concierne.

Los dos medios recogen la misma recomendación de Clarke y Hanley: actualizar el dispositivo y mover los fondos Taproot. Cointelegraph añade que recomiendan además trasladar los fondos a una cartera generada con una frase de recuperación completamente nueva. Antes de hacerlo, comprueba las instrucciones de actualización en la web oficial de Ledger, escribiendo tú la dirección en el navegador, y no pulses enlaces de mensajes, anuncios o correos que prometan «parches». Las oleadas de avisos de seguridad suelen venir acompañadas de falsas alertas que buscan robar tu frase de recuperación. Ledger nunca te pedirá esas 24 palabras.

Aviso importante: esta información procede de investigadores independientes, no de un comunicado de Ledger. Hasta que el fabricante la confirme o la desmienta, no se puede dar por cerrado ni el alcance ni la causa.

En cuanto a Hacienda, si alguien te vaciase una dirección y perdieras criptomonedas, la forma de tratarlo en la declaración está explicada en la respuesta enlazada más abajo.

## Para entenderlo

- [Seguridad en criptomonedas: cómo proteger tus fondos paso a paso](/aprende/seguridad-cripto): repasa las buenas prácticas básicas para una cartera, incluida la actualización de dispositivos y el uso de fuentes oficiales.
- [Seed phrase: qué es y cómo guardarla](/academia/seed-phrase): explica qué es la frase de recuperación y por qué nadie debe pedírtela nunca.
- [Qué hacer en la declaración si te estafan o te hackean](/respuestas/declarar-estafa-o-hackeo): aclara cómo se refleja una pérdida por robo ante Hacienda.
