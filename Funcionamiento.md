# **API PARA LA APLICACIÓN CONVERSOR**

### COMANDOS Y CONSULTAS

1) **Signin:** Registro de usuario (Se requiere Usuario, contraseña y correo). **POST**
2) **Login:** Ingreso del usuario (Se requiere Usuario y contraseña), se valida que el no exista un mismo usuario creado mas de una vez. **POST**
3) **Convertir:** Método para convertir archivo  (Se pide al usuario el archivo a convertir, formato_original,formato_destino) **POST**
4) **Conversión Delete:** Eliminar archivos de conversión. **DEL**
5) **Conversion:** Permite generar la conversion de los archivos del formato_original al formato_destino. **GET**
6) **Conversiones:** Genera resultado de la disponibilidad del archivo, la extención_destino,extension_original, fecha en la que se sube el archivo,status y datos del usuario que genero la solicitud.**GET**