# Notas de uso
* Para crear una nota nueva, clique dos veces sobre un nodo `+` en la vista de árbol y escriba un nombre.
* Para crear una carpeta nueva, clique dos veces sobre un nodo `+` en la vista de árbol y escriba un nombre que termine en `/`; p. ej., `carpeta nueva/`.
* Para editar la paleta de colores predeterminada, clique con el botón secundario sobre un selector de colores.
* Por ahora, los dibujos solo pueden eliminarse completos. (Con el tiempo se solucionará este problema.)
* Los archivos se guardan automáticamente al cerrar la ventana o cuando se abre un archivo diferente.
* El formato del documento se basa casi en su totalidad en el lenguaje estándar y los archivos de estilo de `GtkSourceView`. Si quiere cambiar los colores o las reglas de coloración sintáctica, puede editar ambos en la subcarpeta `sourceview/`.
* El programa carga una hoja de estilos de Gtk+ que se encuentra en `data/stylesheet.css`. Si hay partes de la interfaz cuyo aspecto es erróneo, vacíela.
* Al copipegar texto en otras aplicaciones, los dibujos se convertirán automáticamente en PNG codificados como URL de datos.
* Determinado código Markdown se ocultará («representará») a menos que pose el cursor junto a este.