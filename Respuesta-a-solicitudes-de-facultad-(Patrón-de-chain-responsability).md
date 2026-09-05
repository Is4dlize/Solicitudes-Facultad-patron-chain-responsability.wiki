## Integrantes
Isabella Nossa Orjuela - 20251020097
Juan Felipe Cerón - 20251020095

## Diagrama UML

<img width="750" height="574" alt="image" src="https://github.com/user-attachments/assets/735cda00-dbac-41e4-bb53-bd6c45489c6d" />

## Explicación del código
### Clases: 
__Nivel:__ Es el catálogo de los rangos de las instancias del programa. Únicamente define el número (valor) de cada uno para compararlos, siendo
1. Monitor
2. Docente
3. Coordinación
4. Secretaría
5. Decanatura

__Solicitud:__ Representa el paquete que viaja por la cadena, únicamente guarda 2 datos: La solicitud (descripción) y el nivel que necesita para que sea resuelta (nivelRequerido). Handler la consulta para poder atenderla.

__Handler:__ Clase abstracta, conoce cuál es el siguiente en la cadena (siguiente), sabe su nivel (nivel) y tiene el método atender, el cual sigue la siguiente lógica:
1. Si el nivel alcanza para resolver la solicitud, la resuelve.
2. Si no, revisa si hay otro eslabón después y le pasa la solicitud.
3. Si no hay otro eslabón, informa que quedó sin resolver. 

__MonitorHandler, ProfesorHandler, CoordinadorHandler, SecretariaHandler y DecanaturaHandler__
Son idénticos en estructura, exceptuando el nivel que tiene y el mensaje que proporciona al resolver (resolver). Toda la inteligencia pertenece a la clase Handler.
