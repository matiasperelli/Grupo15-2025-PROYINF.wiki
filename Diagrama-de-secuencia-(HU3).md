El siguiente diagrama muestra como el cliente interactúa con el sistema para enviar su solicitud y consultar el estado. 

Priemero, el cliente envía su solicitud a través del endpoint /evaluar.

Segundo, el motor de scoring procesa la información y devuelve un puntaje con una decisión de aprobado o rechazado.

Tercero, la decisión final se guarda en el sistema PostgreSQL (aprobada o rechazada).

Cuarto, el cliente puede consultar el estado posteriormente mediante el endpoint /estado/{id}.

<img width="627" height="472" alt="image" src="https://github.com/user-attachments/assets/4b7f1e80-ee17-4439-b005-d36d40946d37" />