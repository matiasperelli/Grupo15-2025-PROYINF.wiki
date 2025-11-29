El diagrama muestra el flujo completo que ocurre cuando un cliente solicita el desembolso de su préstamo. El frontend envía la solicitud POST /desembolso al backend, el cual primero consulta la base de datos para verificar que el préstamo esté en estado “Firmado”.
Si el estado no es válido, el backend responde con un error y el proceso termina.

Si el préstamo está firmado, el backend solicita al servicio bancario simulado ejecutar la transferencia del monto hacia la cuenta del cliente. Existen dos posibles resultados:

Transferencia exitosa:
El backend actualiza el estado del préstamo a “Desembolsado”, guarda los datos de la operación (número y fecha) y responde al frontend con la confirmación. El cliente ve el desembolso como completado.

Transferencia fallida:
El backend deja el préstamo en estado “Firmado”, registra el intento fallido, genera una alerta interna y responde al frontend con un mensaje de error. El cliente es informado del problema y puede reintentar.

En síntesis, el diagrama documenta cómo el sistema ejecuta, valida y monitorea el proceso de desembolso, asegurando consistencia y trazabilidad tanto en éxito como en fallo.

<img width="3508" height="2628" alt="image" src="https://github.com/user-attachments/assets/2a261c27-7917-4ee4-a204-f9331dd1eb75" />
