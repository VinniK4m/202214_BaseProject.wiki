### Generalidades

| Entidades| Atributos |
|--|--|
| Aerolinea | nombre, una descripción, una fecha de fundación y una página web  |
| Aeropuerto | nombre, un código, un país y una ciudad  |
| Asociación  Aerolinea y Aeropuerto| un aeropuerto cuenta con múltiples aerolíneas y una aerolínea tiene cobertura en distintos aeropuertos |


| Entidades| Operaciones |
|--|--|
| Aerolinea | findAll, findOne, create, update y delete. *create y update, valide que la fecha de fundación sea en el pasado |
| Aeropuerto | findAll, findOne, create, update y delete. *create y update, valide que el código del aeropuerto únicamente tenga tres caracteres |
|Asociación |  **addAirportToAirline**: Asociar un aeropuerto a una aerolínea. **findAirportsFromAirline**: Obtener los aeropuertos que cubre una aerolínea. **findAirportFromAirline**: Obtener un aeropuerto que cubre una aerolínea. **updateAirportsFromAirline**: Actualizar los aeropuertos que cubre una aerolínea. **deleteAirportFromAirline**: Eliminar los aeropuertos que cubre una aerolínea.|

| Controlador| Ruta | EndPoint |
|--|--|--|
| Aerolinea| /airlines | findAll, findOne, create, update y delete |
| Aeropuerto | /airports  | findAll, findOne, create, update y delete |
| Aerolinea-Aeropuerto | /airlines/1/airports/4 | addAirportToAirline, findAirportsFromAirline, findAirportFromAirline, updateAirportsFromAirline, deleteAirportFromAirline |
