El siguiente diagrama muestra cómo el cliente interactúa con la aplicación web para obtener su evaluación de riesgo de manera inmediata al realizar la simulación del préstamo.

Primero, el cliente ingresa los datos de simulación monto, plazo e ingresos en la interfaz web y presiona el botón “Simular y Evaluar”.
Segundo, la interfaz web envía estos datos al backend mediante el endpoint /evaluar.
Tercero, el motor de scoring calcula el puntaje de riesgo usando los parámetros ingresados y devuelve al backend un resultado en formato JSON que incluye el puntaje y el estado del cliente.
Cuarto, el backend guarda temporalmente el resultado de la evaluación en la base de datos PostgreSQL.
Finalmente, el cliente visualiza en pantalla el puntaje obtenido y un mensaje que indica si su préstamo fue preaprobado o rechazado, de acuerdo con el umbral de evaluación definido por la institución.
<img width="1573" height="720" alt="image" src="https://github.com/user-attachments/assets/76fbdae5-02de-4143-a8b2-398ca260cca3" />
