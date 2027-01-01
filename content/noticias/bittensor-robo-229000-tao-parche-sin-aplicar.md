---
titulo: "Bittensor sufre el robo de unos 229.000 TAO por un fallo corregido que no se había aplicado"
descripcion: "La fundación dice que el ataque del 30 de diciembre usó un fallo de la librería RISC Zero cuyo parche salió el día 10. La red estuvo parada unas 11 horas."
fecha: 2027-01-01
fuentes:
  - title: "The Block: Bittensor developers failed to apply security fix before 229,000 TAO theft, foundation says"
    url: "https://www.theblock.co/news/ecosystems/2026-12-31-bittensor-developers-failed-to-apply-security-fix-before-229000-tao-theft-foundation-says-458084"
relacionados:
  - title: "Seguridad en criptomonedas: cómo proteger tus fondos paso a paso"
    href: "/aprende/seguridad-cripto"
  - title: "Bridges: qué son los puentes entre cadenas"
    href: "/academia/bridges"
  - title: "Qué hacer con Hacienda si te estafan o te hackean"
    href: "/respuestas/declarar-estafa-o-hackeo"
---
Bittensor, una red descentralizada donde se reparten recompensas en su criptomoneda TAO, sufrió el 30 de diciembre el robo de unos 229.000 TAO. Según la Fundación Opentensor, que lo contó el miércoles y recoge The Block, el ataque aprovechó un fallo de una librería de terceros cuyo parche ya existía desde el 10 de diciembre, pero los desarrolladores de Bittensor no lo habían aplicado.

## Qué ha pasado

Según la fundación, el atacante explotó un fallo en RISC Zero, una librería externa que Bittensor usaba para comprobar la titularidad de carteras durante su migración a firmas resistentes a la computación cuántica. El error permitía que la librería aceptara pruebas fraudulentas. Se conocía con antelación y su corrección salió el 10 de diciembre.

El atacante se hizo con el control de seis cuentas y sacó TAO de cinco de ellas. Unos 159.000 TAO abandonaron la red a través de puentes (bridges) y los desarrolladores lograron asegurar otros 70.000 TAO.

La fundación detalla esta secuencia, en horas UTC, del miércoles:

- 06:22: los productores de bloques pausan la red para proteger la sexta cuenta e impedir que salgan más fondos.
- 10:18: los desarrolladores desactivan el mecanismo de migración afectado.
- 11:05: retiran la clave del atacante de las seis cuentas.
- 17:32: la actividad normal se reanuda.

The Block añade que el ataque llegó aproximadamente una semana después de que Bittensor anunciara su plan de migración poscuántica, que movía las claves de validadores y de gobernanza a nuevas firmas; los titulares individuales de TAO podían sumarse de forma voluntaria. Su cofundador, Jacob Steeves, dijo al medio que el plan incluía una herramienta de emergencia para congelar transferencias autorizadas con firmas antiguas si se producía un ataque.

La fundación asegura que incorporará socios de seguridad para ampliar las auditorías al software de terceros en el que se apoya la cadena, y que compartirá más detalles técnicos esta semana. Según su comunicado, Steeves se ha comprometido a compensar en TAO, en las próximas semanas, a los usuarios afectados que queden sin recuperar sus fondos. De momento no conocemos más que lo que cuenta la propia fundación, y otros medios manejan cifras algo distintas, así que conviene esperar al informe técnico.

## Qué significa para ti si vives en España

Si no tienes TAO, el incidente no te afecta de forma directa. Si los tienes, lo primero es comprobar en los canales oficiales de Bittensor y en tu exchange o cartera si tu saldo figura entre las cuentas afectadas y qué indicaciones dan. Desconfía de cualquier mensaje privado que te ofrezca «recuperar» fondos a cambio de dinero o de tu frase semilla: tras un hackeo suelen aparecer esas estafas.

Si has perdido fondos, conserva las pruebas (transacciones, capturas, comunicaciones) y valora denunciar ante la Policía Nacional o la Guardia Civil. Cómo se refleja una pérdida por robo o estafa en la Renta tiene sus reglas, que explicamos en la respuesta enlazada más abajo; no es un trámite automático.

Más allá de este caso, la lección es útil para cualquiera: un proyecto puede tener un código propio impecable y aun así verse afectado por una dependencia externa sin actualizar. Por eso conviene mantener al día las aplicaciones y carteras que usas, y ser prudente con los puentes entre cadenas, que concentran fondos y han sido un objetivo frecuente de los atacantes.

## Para entenderlo

- [Seguridad en criptomonedas: cómo proteger tus fondos paso a paso](/aprende/seguridad-cripto): buenas prácticas para custodiar tus criptomonedas y reducir riesgos.
- [Bridges: qué son los puentes entre cadenas](/academia/bridges): para entender cómo salieron unos 159.000 TAO de la red y por qué estos puentes son delicados.
- [Qué hacer con Hacienda si te estafan o te hackean](/respuestas/declarar-estafa-o-hackeo): cómo se trata fiscalmente una pérdida por robo.
