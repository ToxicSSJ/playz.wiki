# Estilo de Programación (PlayZ)

Todas las reglas aquí escritas se usarán para definir el estilo de programación que se usará en el proyecto PlayZ.

Las secciones estarán divididas en hasta 2 partes:

1. Vista previa de las reglas con sus ejemplos.
2. Algunas reglas con ejemplos de cosas que se deben hacer y cosas que no se deben hacer.

<!-- ---------------------------------------------------------------------- -->

## Tabla de Contenidos

1. [**General**](#1-general)
	1. [Comentarios](#comentarios)
	2. [Web.PHP](#webphp)
	3. [Filename](#filename)
2. [**Blade**](#2-blade)
3. [**Propiedades**](#3-pripiedades)
	1. [Test](#1-test)

&#9650; [Table of Contents](#table-of-contents)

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

&#9650; [Comentarios](#comentarios)

<!-- ------------------------------ -->

### 2. Web.PHP

<pre lang=php>
&lt;?php

use Illuminate\Support\Facades\Route;

Route::post('/audio/save', 'AudioController@save')->name("audio.save");
 
</pre>

Se hace referencia a la función del controlador.

<!-- ------------------------------ -->

### 3. Web.PHP

<pre lang=php>
&lt;?php

use Illuminate\Support\Facades\Route;

Route::post('/audio/save', 'AudioController@save')->name("audio.save");
 
</pre>

Se hace referencia a la función del controlador.