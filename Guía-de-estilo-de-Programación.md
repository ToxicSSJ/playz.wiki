# Estilo de Programación (PlayZ)

Todas las reglas aquí escritas se usarán para definir el estilo de programación que se usará en el proyecto PlayZ.

Algunas de las secciones estarán divididas en hasta 2 partes:

1. Vista previa de las reglas con sus ejemplos.
2. Algunas reglas con ejemplos de cosas que se deben hacer y cosas que no se deben hacer.

<!-- ------------------------------ -->

### 1. Comentarios

#### &#10006; No es correcto

<pre lang=php>
&lt;?php

/* Comentario */

// EOF
 
</pre>

&#8627; Incorecto porque se usa /* y */ para un comentario de una sola linea.

#### &#10004; Es correcto

<pre lang=php>
&lt;?php

// Comentario

// EOF
 
</pre>

<!-- ------------------------------ -->

### 2. Constantes

Todas las constantes deben ser escritas en mayusculas.

~~~php
<?php
namespace Vendor\Model;

class Example
{
    const DUMMY = 'dummyDim';
}
~~~

<!-- ------------------------------ -->

### 3. Clases

Las clases se deben declarar con la primera letra en mayúsculas.

~~~php
<?php
namespace Vendor\Model;

class Example
{}
~~~

<!-- ------------------------------ -->

### 4. Metodos

Los nombres de los metodos deben ser declarados en `camelCase()`.

~~~php
<?php
namespace Vendor\Model;

class Example
{

  public function camelCase() {

  }

}
~~~

<!-- ------------------------------ -->

### 5. Tabulación

Utilizar 4 espacios en vez del carácter de tabulación tipico.

<!-- ------------------------------ -->

### 6. Blade Funciones

Por cada etiqueta de función blade utilizar espacios de tabulación para un mejor ordenamiento del codigo.

~~~php
@if(Auth::user()->isAdmin() && !$user->isAdmin())
    <p>{{ __('audios.admin_panel') }}</p>
    <a href="{{ route("users.delete", $user->getId()) }}"><i class="fas fa-trash" title="{{ __('audios.delete') }}"></i> Delete User</a>
@endif
~~~

<!-- ------------------------------ -->

### 7. Las etiquetas HTML deben estar en minusculas.

~~~php
<title></title>
~~~
