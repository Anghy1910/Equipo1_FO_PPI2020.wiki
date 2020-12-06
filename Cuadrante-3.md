## Video PPI Socialización FrontEnd

https://youtu.be/erQbv6YLhAA

## Link Despliegue Aplicativo

## Diseño modelo de entidad-relación

https://app.lucidchart.com/invitations/accept/41121f91-8789-4d43-921d-85fcb568d192

## Diseño modelo relacional

https://app.lucidchart.com/lucidchart/invitations/accept/edf9330b-cc04-4c7e-b4b9-0f92ab5f2537

## Inventario Servicios Backend

<table>
<tr>
  <td><b>Nombre:</b></td>
  <td>Iniciar sesión</td>
</tr>
<tr>
  <td><b>Objetivo</b></td>
  <td>El usuario ingresa usuario y contraseña para poder autenticarse y acceder a las funcionalidades de la aplicación</td>
</tr>

<tr>
  <td><strong><b>Método</b></strong></td>
  <td><strong><b>Url</b></strong></td>
  <td><strong><b>Parámetros</b></strong></td>
  <td><strong><b>Datos</b></strong></td>
</tr>

<tr>
  <td><p>POST</p>
</td>
  <td><p>/iniciodesesion</p>
</td>
  <td><p>{
"usuario" : string,
"password" : string
}
</p>
</td>
  <td><p>{
    "auth": boolean,
    "status": 200,
    "token": string
}
</p>
</td>
</tr>
</table>

<table>
<tr>
  <td><b>Nombre:</b></td>
  <td>Registrarse</td>
</tr>
<tr>
  <td><b>Objetivo</b></td>
  <td>El usuario ingresará usuario, correo, nombre y su contraseña para registrarse y luego hará una encuesta para conocer su grado de inteligencia emocional</td>
</tr>

<tr>
  <td><strong><b>Método</b></strong></td>
  <td><strong><b>Url</b></strong></td>
  <td><strong><b>Parámetros</b></strong></td>
  <td><strong><b>Datos</b></strong></td>
</tr>

<tr>
  <td><p>POST</p>
</td>
  <td><p>/registro</p>
</td>
  <td><p>{
“usuario”: string,
“correo”: string,
“nombre”:string,
“password”: string
}
</p>
</td>
  <td><p>{
 "auth": boolean,
  "status": 200,
  "token": string
}
</p>
</td>
</tr>
<tr>
  <td><p>POST</p>
</td>
  <td><p>/encuesta</p>
</td>
  <td><p>{
“Puntaje": "int"
}
</p>
</td>
  <td><p>{
 "auth": boolean,
  "status": 200
}
</p>
</td>
</tr>
</table>

<table>
<tr>
  <td><b>Nombre:</b></td>
  <td>Perfil</td>
</tr>
<tr>
  <td><b>Objetivo</b></td>
  <td>El usuario ingresa a su perfil y puede visualizar sus datos y eliminar su cuenta</td>
</tr>

<tr>
  <td><strong><b>Método</b></strong></td>
  <td><strong><b>Url</b></strong></td>
  <td><strong><b>Parámetros</b></strong></td>
  <td><strong><b>Datos</b></strong></td>
</tr>

<tr>
  </tr>
<tr>
  <td><p>GET</p>
</td>
  <td><p>/perfil</p>
</td>
  <td><p>{
“nombreusuario”: string,
“correo”: string,
“contraseña”: string,
“fotoperfil”: tinytext
}
</p>
</td>
  <td><p>{
  "status": 200
}
</p>
</td>
</tr>
<tr>
  <td><p>DELETE</p>
</td>
  <td><p>/perfil</p>
</td>
  <td><p>{
“nombreusuario”: string,
“correo”: string,
“contraseña”: string,
“fotoperfil”: tinytext,
“progreso”: string,
}
</p>
</td>
  <td><p>{
  "status": 200
}
</p>
</td>
</tr>
<tr>
  <td><p>PUT</p>
</td>
  <td><p>/perfil/progreso</p>
</td>
  <td><p>{
“tipoemocion”: string,
“tipoactividad”: string
}
</p>
</td>
  <td><p>{
  "status": 200
}
</p>
</td>
</tr>
</tr>
<tr>
  <td><p>GET</p>
</td>
  <td><p>/perfil/progreso</p>
</td>
  <td><p>{
“tipoemocion”: string,
“tipoactividad”: string
}
</p>
</td>
  <td><p>{
  "status": 200
}
</p>
</td>
</tr>
</table>

<table>
<tr>
  <td><b>Nombre:</b></td>
  <td>Emoción diaria</td>
</tr>
<tr>
  <td><b>Objetivo</b></td>
  <td>El usuario selecciona una emoción predominante en su estado animico cada dia</td>
</tr>

<tr>
  <td><strong><b>Método</b></strong></td>
  <td><strong><b>Url</b></strong></td>
  <td><strong><b>Parámetros</b></strong></td>
  <td><strong><b>Datos</b></strong></td>
</tr>

<tr>
  <td><p>POST</p>
</td>
  <td><p>/emociondeldia</p>
</td>
  <td><p>{
“respuesta”: int,
“tipo”: string
}
</p>
</td>
  <td><p>{
    "status": 200,
}
</p>
</td>
</tr>
</table>

<table>
<tr>
  <td><b>Nombre:</b></td>
  <td>Actividad: Escribe sobre tus emociones</td>
</tr>
<tr>
  <td><b>Objetivo</b></td>
  <td>El usuario escribe un tipo diario donde aprende a expresar sus emociones y puede identificar las anteriores</td>
</tr>

<tr>
  <td><strong><b>Método</b></strong></td>
  <td><strong><b>Url</b></strong></td>
  <td><strong><b>Parámetros</b></strong></td>
  <td><strong><b>Datos</b></strong></td>
</tr>

<tr>
  <td><p>POST</p>
</td>
  <td><p>/diario</p>
</td>
  <td><p>{
“titulo”: string,
“contenido”: string,
"fecha": varchar,
}
</p>
</td>
  <td><p>{
    "status": 200,
}
</p>
</td>
</tr>
</table>