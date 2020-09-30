# Reglas de Programación (PlayZ)

Todas las reglas aquí escritas se usarán para definir el la forma en la que se deben desarrollar ciertos componentes dentro del proyecto de PlayZ.

<!-- ---------------------------------------------------------------------- -->

### 1. Comentarios

* Nunca coloque código blade en comentarios HTML puesto que estos se seguirán pre-procesando, y seguirán mostrando información que a futuro podrá ser obsoleta.
* Los comentarios se deben realizar en español (idioma nativo de los desarrolladores).

<!-- ------------------------------ -->

### 2. Rutas

* Nunca declare la función de las rutas dentro del archivo web.php o api.php, en cambio, defina esta declaración en los controladores del proyecto.
* Los nombres de las rutas y las rutas 'en sí' van en inglés.

<!-- ------------------------------ -->

### 3. Textos

* Utilice el sistema de lenguajes de laravel para definir los textos y poderlos obtener desde los archivos `blade.php`.
* Los mensajes de código de error pueden ser textos directos en inglés y preferiblemente en mayusculas.

<!-- ------------------------------ -->

### 4. API

* Si va a definir una ruta para API debe ser definida en el archivo `api.php`.

<!-- ------------------------------ -->

### 5. Modelos

* Utilice de manera obligatoria solo getters y setters en las clases que hagan uso de modelos.
* Conservar las relaciones desarrolladas en los modelos.

<!-- ------------------------------ -->

### 6. Schemas

* Al cambiar schemas comentar los cambios para poderlos tener en cuenta.

<!-- ------------------------------ -->

### 7. CSS

* Todos los css deben ir en la carpeta de CSS que están en assets.

<!-- ------------------------------ -->

### 8. JS

* Todos los js deben ir en la carpeta de JS que están en assets.

<!-- ------------------------------ -->

### 9. Images

* Todas las imágenes deben ir en la carpeta img que está en assets.