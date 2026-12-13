# La hora ahogada

Sótano independiente para VR. El reloj detenido sobre el altar se repite en los exvotos de las rejas y en el pavimento. El descenso revela primero la esfera del suelo y después el mecanismo del fondo.

## Maya

Abre Hora_Ahogada.ma junto a Texturas. La escena está en centímetros con Y hacia arriba. Puedes establecer esta carpeta como proyecto mediante workspace.mel. Pulsa 6 para ver las texturas. Capturas contiene seis vistas del visor con oclusión ambiental. La escena se entrega sin luces ni claves.

## Unity

Copia la carpeta Unity con su subcarpeta Texturas a Assets. El FBX usa centímetros. Con la conversión de unidades del importador activa, deja la escala del objeto en (1, 1, 1). El factor 1,2424 de la casa ya se tuvo en cuenta al modelar el acceso. Si emparentas el sótano con la casa, conserva la escala mundial.

El origen está en el centro del dibujo del suelo. La sala mide 14 × 16 m y la zona libre comprobada mide 10 × 12 m. El umbral está a 4,20 m de altura y a 16,08 m del centro sobre el eje Z de Maya. La escalera tiene 24 peldaños de 17,5 × 28 cm. Como referencia para la llegada, el punto (0, 0, 550) cm en Maya mira hacia el reloj, en dirección −Z.

Dentro de Acceso, Puerta_ANIM gira sobre la bisagra izquierda en Y. Bloqueo_ANIM agrupa las cadenas, los anclajes y el candado con el pivote en el cierre. Marco es fijo. Si se van a mover, deja los dos grupos móviles fuera del agrupamiento estático.

Hay 50 mallas con 74.513 triángulos y cuatro materiales. Cada material HA_* usa el PNG de igual nombre como color base en sRGB. Si tu pipeline requiere reasignación, utiliza el shader de tu proyecto. El atlas HA_Oficios reúne metales, piedra, vidrio, cera, tela y esferas. Las UV de texturas se reutilizan. Para hornear luz, genera UV secundarias en el importador.

Se verificaron los mapas y pivotes al abrir el MA y reimportar el FBX en Maya desde otra ubicación. Falta integrar en Unity, poner colisiones e iluminación y medir en el visor objetivo. No incluye fantasma ni animación.
