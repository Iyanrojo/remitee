# Registro de revisiones de Remitee

Cada ronda del agente revisor se añade arriba: fecha, qué se observó, qué se cambió y qué queda pendiente.

## Estética collage de fotolibro · 3 dic 2026 (encargo de Iyán)

Sustituye al rediseño artesanal de la mañana. Referencias: libros de Alec Soth y la limpieza de WeTransfer. Papel con trama suave, biblioteca de 13 fotos en `fotos/`, portada como collage (carta escaneada, habitación, manos leyendo) con índice de fotos con número de página, notas a boli azul, listas como índices, botones negros. Descubrir ilustra los intereses con fotos de la biblioteca (la cara sigue oculta hasta el match). Fuentes: Inter Tight, Inter y Covered By Your Grace. Pendiente: tanda de fotos con personas (después) y fotos más frías (mar, niebla) para equilibrar.

## Rediseño artesanal · 3 dic 2026 (encargo de Iyán)

Toda la web (portada e interior) pasa a una estética hecha a mano a partir de las referencias de Iyán: cartas antiguas, libretas de rayas y fotolibros con anotaciones a rotulador. Papel con grano, tinta azul de bolígrafo, lacre rojo, sellos de tampón, cinta adhesiva y notas amarillas; letra a mano para titulares, cursiva para cartas y máquina de escribir para códigos. La portada sustituye el vídeo por un collage (carta, sobre con sello y matasellos, lacre y dos copias de fotos con pie y número de página). Modo oscuro como «escritorio de noche». Las pruebas sirven ahora las fuentes reales en local (`tests/fonts/`). Pendiente: incorporar las fotografías propias de Iyán cuando las mande.

## Ronda 8 · 27 nov 2026

**Qué vi.** Pruebas en verde (94/94) y la auditoría de nombres accesibles, etiquetas y áreas táctiles salió limpia en Descubrir, Cartas, Perfil, landing y acceso (es/en). El problema serio estaba en el Perfil: los cambios solo se guardaban con «Guardar cambios», que está al final de un formulario muy largo (unos 3.000 px en móvil). Si cambiabas la profesión arriba y tocabas otra pestaña, o cambiabas de idioma, lo escrito se perdía sin avisar. Las biografías decían «Máximo 200/800 caracteres» sin contador, aunque el tutorial de alta sí lo tiene. Seguía pendiente un control visible para pausar el vídeo del hero (WCAG 2.2.2).

**Qué cambié.**
- Perfil con cambios sin guardar: «Guardar cambios» se queda pegado abajo (encima de la barra de pestañas en móvil; abajo del todo en escritorio) hasta que guardas.
- Si te vas a otra pestaña con cambios, se guardan solos y sale «Cambios del perfil guardados»; si falta un dato obligatorio no se guarda nada y se avisa. Cambiar de idioma conserva lo que estabas escribiendo. Los interruptores de avisos y los pies de foto siguen guardándose al momento, como antes.
- Biografía breve y extensa con contador en vivo («4/200», «0/800»).
- Vídeo del hero: botón redondo de 44 px para pausar o reproducir, con nombre bilingüe («Pausar vídeo / Pause video»). Con «reducir movimiento» empieza quieto y el botón ofrece reproducirlo.
- Pruebas: botón del vídeo y su cambio de estado, contador, botón pegado sin pisar las pestañas, idioma que no borra, guardado al salir y no guardado con un obligatorio vacío (103/103).

**Pendiente.** Revisar con lector de pantalla real (VoiceOver/TalkBack) el anuncio de las ventanas. Los campos del Perfil siguen midiendo 27 px de alto (la tarjeta entera no enfoca el campo al tocar el relleno); valorar que tocar la tarjeta lleve al campo. Al volver a pintar el Perfil tras subir una foto, «Guardar cambios» puede seguir pegado aunque los datos ya se guardaron con la foto (inofensivo).

**Propuesta para Iyán.** Siguen abiertas: retomar el tutorial al iniciar sesión sin haberlo terminado (ronda 1); decidir si «correspondencias» cuenta desde la primera carta enviada o solo con respuesta (ronda 2); y un botón «Quiero Plus» que avise a administración mientras no haya pagos (rondas 5–7). Nueva, menor: confirmar que te parece bien el guardado automático del Perfil al cambiar de pestaña (la alternativa sería preguntar antes de salir).

## Ronda 7 · 26 nov 2026

**Qué vi.** Pruebas en verde (86/86). La pantalla Cartas vacía (lo primero que ve quien aún no tiene match) solo decía «Aún no tienes correspondencias» sin ninguna acción: callejón sin salida. El vídeo del hero se reproduce en bucle infinito aunque el sistema pida «reducir movimiento» y no tiene botón de pausa. El enlace «¿Ya tienes cuenta? Entra» de la landing medía 17 px de alto y «Ver perfil completo» en Descubrir 30 px. Los avisos flotantes tapan contenido (en Descubrir, justo la explicación del match) durante hasta 7 s y no se podían quitar. Lo de la imagen lavada del hero en escritorio (pendiente de la ronda 6) no es un fallo: el vídeo entra con un fundido de 2,5 s y la captura lo pilla a medias.

**Qué cambié.**
- Cartas sin correspondencias: botón «Descubrir perfiles / Discover profiles» que lleva a Descubrir.
- Vídeo del hero con «reducir movimiento»: no se reproduce en bucle; se queda quieto en su primer fotograma.
- Áreas táctiles: «¿Ya tienes cuenta? Entra» ampliada con pseudoelemento invisible (sin mover el diseño) y «Ver perfil completo» a 44 px de alto.
- Avisos flotantes: se cierran al tocarlos.
- Pruebas: área táctil del enlace de acceso (móvil y escritorio), vídeo quieto con movimiento reducido, botón de Cartas vacía y su destino, aviso que se cierra al tocarlo y altura de «Ver perfil completo» (94/94).

**Pendiente.** El alias de la vista previa de la ventana Plus: comprobado a 360 × 640 y cabe entero, se puede dar por cerrado. Revisar con lector de pantalla real (VoiceOver/TalkBack) el anuncio de las ventanas. Los campos del formulario del Perfil miden 27 px de alto, aunque toda la tarjeta con su etiqueta es pulsable; valorar si basta. Un control visible de pausa para el vídeo del hero (WCAG 2.2.2) para quien no tenga activado «reducir movimiento».

**Propuesta para Iyán.** Siguen abiertas: retomar el tutorial al iniciar sesión sin haberlo terminado (ronda 1); decidir si «correspondencias» cuenta desde la primera carta enviada o solo con respuesta (ronda 2); y un botón «Quiero Plus» que avise a administración mientras no haya pagos (rondas 5 y 6): en la web real, al agotar los 5 perfiles, «Suscribirme a Remitee Plus» abre una ventana que solo dice que lo activa el equipo, sin forma de pedirlo.

## Ronda 6 · 25 nov 2026

**Qué vi.** Pruebas en verde (77/77). En la pantalla de acceso no había forma de ver la contraseña al escribirla (en móvil es fácil equivocarse y el alta exige 8 caracteres). Los errores del formulario («Escribe un email válido», «La contraseña necesita…») solo salían en un aviso flotante: el campo no se marcaba, el foco se quedaba en el botón y un lector de pantalla no sabía qué campo fallaba. Las pestañas «Crear cuenta / Ya tengo cuenta» tenían `role="tab"` pero no indicaban cuál estaba activa. Al hacer match, detrás de la ventana «¡Es mutuo!» aparecía además el aviso flotante «Match con Ana.», que repetía lo mismo. Seguía pendiente desde la ronda 3 que el arco del mapa hacia una ciudad desplazada (Bilbao junto a Santander) apuntaba a su posición real y no a su punto.

**Qué cambié.**
- Contraseña: botón «Mostrar / Ocultar» dentro del campo (área táctil de 44 px, `aria-pressed` y nombre accesible bilingüe).
- Formulario de acceso: si un dato no vale, ese campo se marca con borde `--bad`, `aria-invalid` y recibe el foco; la marca se quita al corregirlo. También en «He olvidado mi contraseña» sin email.
- Pestañas del acceso con `aria-selected`.
- Match: el aviso se sigue guardando en Avisos (campana) pero ya no sale flotando detrás de la ventana del match (`notify(…, quiet)`).
- Mapa: punto y arco usan la misma posición, así que el arco llega al punto separado.
- Pruebas: pestaña activa anunciada, mostrar/ocultar contraseña y su área táctil, campo con error marcado y enfocado, marca que se quita al corregir, match sin aviso duplicado pero guardado en Avisos y arcos que terminan en su punto (86/86).

**Pendiente.** El alias de la vista previa de la ventana Plus («Prueba ✓») se podría quitar en pantallas muy bajas. Revisar con lector de pantalla real (VoiceOver/TalkBack) el anuncio de las ventanas. En escritorio la imagen del hero de la landing se ve muy lavada en la captura (parece el póster del vídeo con velo claro); comprobar en la web real si es intencionado.

**Propuesta para Iyán.** Siguen abiertas: retomar el tutorial al iniciar sesión sin haberlo terminado (ronda 1); decidir si «correspondencias» cuenta desde la primera carta enviada o solo con respuesta (ronda 2); y un botón «Quiero Plus» que avise a administración mientras no haya pagos (ronda 5). Esta última pesa más ahora: al agotar los 5 perfiles del día, «Suscribirme a Remitee Plus» abre una ventana que solo tiene «Cerrar».

## Ronda 5 · 24 nov 2026

**Qué vi.** Pruebas en verde (67/67). En el Perfil, la tarjeta «Hazte Remitee Plus» mostraba el tick azul a todo color aunque no tengas Plus: parecía que ya estaba activo. Ninguna ventana (Plus, Avisos, Match, Enviar carta, Cómo funciona, ficha de administración) se cerraba con Esc, el foco se quedaba detrás de la ventana y con Tab se salía a la página; solo dos tenían `role="dialog"`. Varios controles táctiles se quedaban muy por debajo de 44 px: «← Anterior» en Descubrir (24 px de alto), «← Volver»/«← Cartas» (27 px), «Anterior/Siguiente» de la animación del sobre (30 px) y los puntos de paso (8 × 8 px). Faltaba la captura de «Cómo funciona» en oscuro (pendiente de la ronda 4): revisada, se ve bien.

**Qué cambié.**
- Tarjeta de Remitee Plus: sin suscripción, el tick sale apagado en gris y con una flecha «›», así se lee como invitación; con Plus sigue en azul.
- Ventanas: al abrirse reciben el foco, se marcan con `role="dialog"`, `aria-modal` y el título como nombre; Tab y Mayús+Tab no salen de la ventana; Esc la cierra usando su propio botón (Cerrar, Más tarde, Cancelar, Entendido) y el foco vuelve al botón que la abrió. El tutorial de alta no se cierra con Esc y la foto ampliada mantiene su propio Esc.
- Áreas táctiles ampliadas con un pseudoelemento invisible (sin mover el diseño) en «Anterior», «Volver», los botones de la animación y los puntos de paso.
- Pruebas: tick apagado sin Plus, foco dentro de la ventana, Tab atrapado, Esc cierra y devuelve el foco, Esc en «Cómo funciona», área táctil de los puntos y captura `10c-como-oscuro.png` (77/77). Quitado del repositorio `tests/__pycache__` y añadido a `.gitignore`.

**Pendiente.** El arco del mapa hacia una ciudad desplazada sigue apuntando a su posición real. El alias de la vista previa de la ventana Plus («Prueba ✓») se podría quitar en pantallas muy bajas. Revisar con lector de pantalla real (VoiceOver/TalkBack) el anuncio de las ventanas.

**Propuesta para Iyán.** Siguen abiertas: retomar el tutorial al iniciar sesión sin haberlo terminado (ronda 1) y decidir si «correspondencias» cuenta desde la primera carta enviada o solo con respuesta (ronda 2). Nueva: en la web real la ventana de Remitee Plus no tiene ningún botón para pedirlo (solo «Cerrar»); hasta que haya pagos, ¿añadimos un «Quiero Plus» que avise a administración por email?

## Remitee Plus con tick azul · 24 nov 2026 (encargo de Iyán)

El aviso «Email verificado / Identidad verificada con Google» del Perfil sale solo la primera vez que se entra tras verificar (se guarda `vSeen`). Remitee Plus pasa a ser una suscripción mensual con perfiles ilimitados y tick azul junto al alias (Descubrir, Cartas, correspondencia, Perfil y panel de administración); tarjeta en el Perfil y ventana explicativa. Sin pagos todavía: en la web real lo activa administración desde la ficha de cada persona; en el prototipo se simula. **Reglas nuevas: el dueño no puede ponerse `plus` ni quitarse `hidden`; hay que publicarlas en Firebase.**

## Ronda 4 · 24 nov 2026

**Qué vi.** Pruebas en verde (57/57). Tras enviar una carta, la ventana de correspondencia decía «Le toca a Ana» junto a «Tu plazo queda en pausa…», mientras el anillo mostraba el plazo de Ana: dos plazos distintos en la misma caja y ninguna fecha. El aviso «Perfil creado. Tu código de buzón es ROCA-8450» partía el código en dos líneas y desaparecía a los 3 s, poco para apuntar un dato importante; además el aviso no se anunciaba a lectores de pantalla. Los selectores (Edad, Cómo quieres que te presentemos) y los desplegables «Quién es Ana» no tenían anillo de foco con teclado. En «Cómo funciona» los personajes de la otra persona seguían con pastel y texto fijos (pendiente de la ronda 3).

**Qué cambié.**
- Correspondencia, carta enviada y aún en camino: «Tu carta va camino de nuestra oficina y tu plazo queda en pausa hasta que llegue. Ana tiene hasta el 13 dic para responder.» (coincide con el anillo).
- Avisos (toast): `role="status"` para lectores de pantalla, los códigos de buzón no se parten y la duración crece con la longitud del texto (de 3,2 a 7 s).
- Anillo de foco también en `select`, `summary` y elementos con `tabindex`.
- «Cómo funciona»: la figura de la otra persona usa `--tint1` y `--on-tint`, y la inicial propia `--on-accent`, así que se adaptan al modo oscuro.
- Pruebas: aviso anunciable con el código sin partir y aviso de plazo con fecha tras enviar (59/59).

**Pendiente.** El arco del mapa hacia una ciudad desplazada sigue apuntando a su posición real. Los intereses los escribe cada persona y salen en su idioma también con la app en inglés (es contenido de usuario; no se traduce). No hay captura de «Cómo funciona» en oscuro en las pruebas: convendría añadirla.

**Propuesta para Iyán.** Siguen abiertas: retomar el tutorial al iniciar sesión sin haberlo terminado (ronda 1) y decidir si «correspondencias» cuenta desde la primera carta enviada o solo con respuesta (en el Perfil sale «0 correspondencias · 1 país»).

## Email de verificación · 24 nov 2026 (aviso de Iyán: «no les llega el email»)

El envío fallaba en silencio: si Firebase rechazaba la URL de vuelta (dominio no autorizado) o el límite de envíos, no se avisaba a nadie. Ahora, si la URL falla, se reenvía sin ella; la pantalla «Revisa tu email» avisa si no se pudo enviar, indica el remitente (noreply@remitee-c36cf.firebaseapp.com) y sugiere mirar en spam. Pendiente en la consola de Firebase: comprobar dominios autorizados y personalizar la plantilla del email.

## Ronda 3 · 23 nov 2026

**Qué vi.** Pruebas en verde (53/53). En escritorio seguía la cabecera doble: barra de pestañas arriba y, debajo, otra fila con el logo y los botones, que empujaba el contenido unos 90 px. En modo oscuro los avatares sin foto (círculos pastel con candado o inicial) eran manchas casi blancas que deslumbraban sobre el fondo oscuro. En el Perfil, cuando una carta iba a una ciudad muy cercana a la tuya (Santander–Bilbao), su punto quedaba tapado por el de casa. En Cartas la segunda línea repetía la etiqueta («Enviada · le toca a Ana» / «Tu carta · enviada») sin aportar nada.

**Qué cambié.**
- Escritorio: una sola barra fija arriba con el logo a la izquierda, las pestañas en el centro y los botones a la derecha. Entre 820 y 1079 px «Cómo funciona» pasa a «?» y las pestañas se centran en el hueco libre para no solaparse (también con el botón de administración).
- Avatares sin foto con fondos en variables (`--tint1`…`--tint5`, `--on-tint`): pastel en claro y tonos apagados con inicial clara en oscuro.
- Mapa de cartas: si una ciudad cae casi encima de casa, su punto se separa unos píxeles para que se vean los dos.
- Cartas: la línea de una carta tuya enviada incluye la fecha de su fase («Tu carta · enviada · 23 nov»).
- Pruebas: la cabecera de escritorio está en una sola barra y los botones no se solapan con las pestañas, también a 820 px con administración (56/56).

**Pendiente.** El arco del mapa hacia una ciudad desplazada sigue apuntando a su posición real (es casi invisible, pero se podría unificar). En el Perfil, con 0 correspondencias puede salir «1 país» (pendiente de la decisión de abajo). Los fondos pastel de las animaciones de «Cómo funciona» (`.fl-them`, `.pp-them`) siguen fijos; revisar en oscuro.

**Propuesta para Iyán.** Siguen abiertas: retomar el tutorial al iniciar sesión sin haberlo terminado (ronda 1) y decidir si «correspondencias» cuenta desde la primera carta enviada o solo con respuesta, para que contador y mapa coincidan (ronda 2).

## Panel de administración · 23 nov 2026 (encargo de Iyán)

Nuevo panel `#admin` con resumen, personas, buzón central (código → dirección) y matches; moderación para ocultar perfiles en Descubrir; fecha de alta (`createdAt`) en los perfiles nuevos. **Reglas nuevas en `firestore.rules`: Iyán tiene que publicarlas en Firebase.** Pruebas añadidas (panel en móvil y escritorio, buzón, match, ocultar perfil).

## Ronda 2 · 23 nov 2026

**Qué vi.** Pruebas en verde (34/34). En el Perfil propio los textos salían en tercera persona («Escribe en», «Escribe desde Santander») y el mapa decía Santander mientras los datos decían Cantabria. En Cartas el anillo («19 d») no decía de quién era el plazo, y con «le toca a Ana» al lado se podía leer como plazo propio. Los botones redondos de la cabecera miden 38 px, por debajo de los 44 px táctiles recomendados. Los sobres vacíos de la valoración apenas se veían (trazo con el color de las líneas de separación).

**Qué cambié.**
- Perfil propio en segunda persona: «Escribes en», «Escribes desde Cantabria» (la misma zona que en tus datos) y mapa vacío «Todavía no has enviado cartas. Tu mapa empieza con la primera.». Los perfiles ajenos no cambian.
- Bajo el anillo de cada correspondencia en Cartas aparece «tu plazo» o «plazo de Ana» (en inglés «your time» / «Ana's time»), con recorte si el alias es largo.
- Área táctil de 44 px en los botones de cabecera (Cómo funciona, avisos, idioma, tema) sin cambiar su aspecto.
- Sobres vacíos de la valoración con trazo `--muted` semitransparente: se distinguen en claro y en oscuro.
- Pruebas: nueva comprobación de que el anillo indica de quién es el plazo (35/35).

**Pendiente.** Cabecera doble en escritorio (barra de pestañas arriba + logo y botones debajo). En el Perfil, con 0 correspondencias puede salir «1 país» porque el mapa cuenta cartas enviadas y el contador solo correspondencias con respuesta; conviene unificar el criterio. El punto de casa y el de Bilbao se solapan en el mapa (ciudades muy cercanas).

**Propuesta para Iyán.** Sigue abierta la de la ronda 1 (retomar el tutorial al iniciar sesión sin haberlo terminado). Nueva: decidir si «correspondencias» debe contar desde la primera carta enviada o solo cuando hay respuesta, para que contador y mapa digan lo mismo.

## Ronda 1 · 23 nov 2026

**Qué vi.** Las pruebas pasaban (28/28), pero un usuario que volvía con sesión iniciada lanzaba un error de JavaScript (`#vph` ya no existía cuando cargaba el vídeo). El reloj de simulación (+1 día / +7 días) se veía en producción y permitía saltarse los plazos. El botón principal tenía poco contraste en oscuro (≈2,6:1) y el gris de texto también en claro (≈3,1:1). El aviso inferior tapaba el botón de Descubrir. En escritorio había un hueco de unos 100 px bajo el titular y la franja azul quedaba cortada. El selector de foto del Perfil salía nativo y en inglés.

**Qué cambié.**
- Arreglado el error al volver con sesión iniciada.
- El reloj de simulación solo aparece en modo demo o con `?sim` en la URL.
- Nuevo token `--on-accent` (blanco en claro, casi negro en oscuro) para el texto sobre el azul; `--muted` claro pasa a `#6b7186`. Ambos superan AA.
- Aviso (toast) más arriba, con esquinas de 16 px y ancho máximo; quitado el `z-index` duplicado.
- Titular de escritorio en una línea por frase (sin hueco) y franja azul a todo el ancho.
- Botón propio y bilingüe para la foto del Perfil; «Sobre Ana» pasa a «Quién es Ana» para no confundirlo con los sobres.
- Pruebas: los pasos en oscuro, escritorio e inglés ahora entran con un perfil real (antes se quedaban en la landing) y comprueban que no aparece el reloj de simulación.

**Pendiente.** Indicar de quién es el plazo bajo el anillo («plazo de Ana»); mapa del propio perfil en segunda persona; cabecera doble en escritorio; botones de cabecera de 44 px en móvil.

**Propuesta para Iyán.** Quien inicia sesión pero no terminó el tutorial vuelve a la landing; quizá debería retomar el tutorial directamente.
