El siguiente diagrama muestra cómo el cliente completa la firma digital del contrato y pagaré una vez que su solicitud de préstamo ha sido aprobada.

Primero, el cliente accede a la sección de firma desde la aplicación web, momento en el cual la interfaz solicita al backend el contrato asociado a la solicitud aprobada. Segundo, el backend valida el estado de la solicitud, obtiene el contrato correspondiente y lo envía a la interfaz web para que el cliente pueda revisarlo. Tercero, el cliente inicia el proceso de autenticación mediante ClaveÚnica o biometría, y el backend coordina esta validación con el servicio de autenticación externo, el cual responde con éxito o fallo. Si la autenticación es exitosa, la interfaz envía al backend la solicitud de firma junto con el hash del documento y el consentimiento del usuario.

Cuarto, el backend envía el hash del documento al servicio de firma digital, que genera la firma electrónica y devuelve el archivo firmado. Luego, el backend almacena esta evidencia en el servicio de almacenamiento (local o S3) y registra en la base de datos PostgreSQL el estado actualizado del préstamo, marcándolo como “Firmado” junto con la URL del documento firmado. Finalmente, el cliente visualiza en la aplicación web la confirmación de que el contrato fue firmado exitosamente, y puede consultar el estado o descargar la evidencia cuando lo requiera.


<img width="1000" height="600" alt="Mermaid Chart - Create complex, visual diagrams with text -2025-11-08-001632" src="https://github.com/user-attachments/assets/b71cbe87-ad2c-4fe0-8b0f-86ed9c0766dd" />
