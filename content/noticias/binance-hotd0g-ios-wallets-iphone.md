---
titulo: "Binance avisa de Hotd0g, una falla sin parche de iOS que podría dejar al descubierto datos de wallets en iPhone"
descripcion: "Binance alerta de Hotd0g, una falla de iOS aún sin corregir que permite a una app maliciosa leer archivos de otras apps. Qué sabemos y qué hacer."
fecha: 2026-12-15
fuentes:
  - title: "GitHub (lostfnm): Hotd0g, análisis técnico del investigador"
    url: "https://github.com/lostfnm/hotd0g"
  - title: "CriptoNoticias: Binance advierte que una falla de iOS pone en riesgo las wallets de iPhone"
    url: "https://www.criptonoticias.com/seguridad-bitcoin/binance-advierte-falla-ios-pone-riesgo-wallets-iphone/"
  - title: "Crypto Briefing: Binance warns iPhone users about the Hotd0g iOS flaw"
    url: "https://cryptobriefing.com/binance-warns-hotd0g-ios-vulnerability/"
relacionados:
  - title: "Seguridad en criptomonedas: cómo proteger tus fondos paso a paso"
    href: "/aprende/seguridad-cripto"
  - title: "Qué es una frase semilla y cómo guardarla"
    href: "/academia/seed-phrase"
  - title: "Qué es una wallet y qué tipos hay"
    href: "/academia/wallet"
---
Binance ha avisado a los usuarios de iPhone de Hotd0g, una vulnerabilidad de iOS que rompe el aislamiento entre aplicaciones y que, de momento, no tiene parche. La alerta se difundió el 14 de diciembre de 2026, después de que el investigador que la descubrió publicara los detalles técnicos. No hay casos conocidos de robo de fondos, pero conviene revisar qué guardas en el móvil.

## Qué ha pasado
Hotd0g es lo que en seguridad se llama un «sandbox escape»: iOS aísla cada app en un espacio propio para que una no pueda leer los datos de otra, y esta falla permite saltarse esa barrera. Según el análisis publicado en GitHub por el investigador Simon Münch (usuario lostfnm), una app instalada en el teléfono podría leer y escribir en las carpetas de datos de otras aplicaciones y en la zona multimedia del dispositivo, incluida la biblioteca de fotos. Él mismo deja fuera el Llavero de Apple, que no se ve afectado.

Münch cuenta que avisó a Apple el 24 de julio de 2026 y que, tras cinco meses sin avances, publicó la explicación técnica entre el 11 y el 13 de diciembre. Según su descripción, la falla alcanza desde iOS 15.0 hasta la versión candidata de iOS 27.3, lo que incluye iOS 27.2.1, la última versión pública en ese momento. Son datos que da el propio investigador: no hemos podido contrastarlos con un aviso de Apple, y los medios consultados indican que no hay corrección ni identificador CVE asignado.

Hay un límite importante: el ataque exige que una app maliciosa ya esté instalada y en ejecución en el iPhone. No basta con visitar una página web, y no se ha descrito como ataque remoto. Crypto Briefing señala que no se ha informado de explotación activa, aunque ya han empezado a aparecer pruebas de concepto en herramientas de la comunidad.

Según CriptoNoticias, Binance recomienda eliminar las apps instaladas fuera de la App Store, revisar en Ajustes los perfiles y apps desconocidos, borrar de las fotos cualquier captura de frases semilla o claves privadas (también de «Eliminados recientemente» y de iCloud Fotos) y, si se sospecha una exposición, crear una wallet nueva desde un dispositivo limpio y mover allí los fondos. Es la segunda advertencia de este tipo en poco tiempo: el 10 de noviembre la plataforma ya avisó de otra falla de iOS distinta, llamada worse_query.

## Qué significa para ti si vives en España
Si usas un iPhone solo con apps de la App Store y no guardas tus claves en el móvil, el riesgo práctico es bajo, porque el ataque necesita que antes se instale una app maliciosa. Aun así, el caso deja claro qué hábitos son peligrosos: hacer una captura de la frase semilla, dejarla en notas o subirla a iCloud. Cualquier cosa que esté en el teléfono sin cifrar es lo que esta falla pondría al alcance de una app hostil.

Afecta sobre todo a quien instala apps desde fuera de la tienda oficial. Si lo haces, desconfía de las apps de origen dudoso y, sobre todo, de las que prometen «reparar» o «revisar la seguridad» de tu wallet.

Si crees que tu frase semilla ha estado en el móvil de alguna forma, la medida de fondo es crear una wallet nueva en un dispositivo limpio y traspasar los fondos; mover cripto entre wallets propias no suele tener consecuencias fiscales, pero guarda los justificantes. Ten presente que esto es información, no una recomendación de inversión ni asesoramiento personalizado.

## Para entenderlo
- [Seguridad en criptomonedas](/aprende/seguridad-cripto): una guía paso a paso para proteger tus claves y reducir riesgos en el móvil.
- [Frase semilla](/academia/seed-phrase): explica por qué esas palabras dan acceso total a tus fondos y cómo guardarlas fuera del teléfono.
- [Wallet](/academia/wallet): ayuda a distinguir entre wallets en el móvil y wallets de hardware, que guardan las claves aparte.
