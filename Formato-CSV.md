<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Documentación del Formato CSV</h1>
<p>Este documento define la estructura del archivo CSV utilizado en nuestro sistema para gestionar datos de usuarios.</p>
<h2>Estructura General</h2>
<p>El archivo debe ser un CSV (valores separados por comas) con los siguientes campos en el orden especificado:</p>
<pre><code>nombre,apellido1,apellido2,email,telefono,centro,grupo
</code></pre>
<h2>Descripción de Campos</h2>

Campo | Descripción | Formato | Ejemplo
-- | -- | -- | --
nombre | Nombre del usuario | Texto | María
apellido1 | Primer apellido | Texto | García
apellido2 | Segundo apellido | Texto | López
email | Correo electrónico | Dirección de email válida | maria.garcia@ejemplo.com
telefono | Número de teléfono | Numérico | 612345678
centro | Centro educativo o laboral | Texto | IES Fernando III
grupo | Grupo o departamento | Texto | 2º Bachillerato A


<h2>Ejemplo de Registro</h2>
<pre><code>María,García,López,maria.garcia@ejemplo.com,612345678,IES Fernando III,2º Bachillerato A
</code></pre>
<h2>Consideraciones Importantes</h2>
<ul>
<li>No incluir cabeceras adicionales en el archivo</li>
<li>No usar comillas para encerrar los campos, a menos que el texto contenga comas</li>
<li>Todos los campos son obligatorios</li>
<li>Codificación recomendada: UTF-8</li>
<li>No incluir caracteres especiales en los nombres de archivo</li>
</ul>
<h2>Ejemplo de Archivo Completo</h2>
<pre><code>Juan,Pérez,Gómez,juan.perez@ejemplo.com,611222333,IES Fernando III,1º ESO B
María,García,López,maria.garcia@ejemplo.com,612345678,IES Fernando III,2º Bachillerato A
Carlos,Martínez,Ruiz,carlos.martinez@ejemplo.com,633444555,CEIP Cervantes,5º Primaria C
</code></pre>
<h2>Proceso de Importación</h2>
<ol>
<li>Crear el archivo CSV siguiendo el formato especificado</li>
<li>Asegurarse de que todos los campos están completos</li>
<li>Guardar el archivo con extensión <code>.csv</code></li>
<li>Importar a través del sistema según el procedimiento establecido</li>
</ol></body></html><!--EndFragment-->
</body>
</html>