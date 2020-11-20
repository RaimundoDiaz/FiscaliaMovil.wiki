
Explicación modelo de la Base de Datos:
![Modelo Entidad Relación de Fiscalía Móvil](https://i.imgur.com/fTkBcOR.png)
- **AliasAccused**: `alias_accused.rb`, “Alias de acusado”, modelo que relaciona los múltiples alias que puede tener un imputado.*

- **Crime**: `crime.rb`, “Crimen”, modelo que contiene todos los crímenes exportados desde la base de datos entregada por Carlos Martinez

- **CrimeInAccused**: `crime_in_accused.rb`, “Crimen del acusado”, modelo que relaciona al imputado, procedimiento y el crimen que cometió y contiene un atributo booleano preponderant que señala si el crimen de ese procedimiento es preponderante o no.

- **Person**: `person.rb`, “Persona”, modelo que contiene los datos de todas las personas relacionadas con los procedimientos (exceptuando fiscales y policías). Para determinar si una persona es testigo, víctima o imputado, por favor revisar el modelo PersonInProcedure. Los atributos de este modelo son:

* `name`: (Nombre)
* `last_name`: (Apellido)
* `rut`: (Rut)
* `birthday`: (Fecha de nacimiento)
* `deceased`: (Fallecido)
* `contact` : (Información de contacto)

- **PersonInProcedure**: `person_in_procedure.rb`, “Persona en el procedimiento”, modelo que determina si la persona relacionada con el procedimiento es una víctima, testigo o imputado, esto es determinado por el integer rol :

* 0: Imputado
* 1: Testigo
* 2: Víctima

- **Tag**: `tag.rb`, “Marcas”, modelo que contiene el nombre de cada marca

- **Tagging**: `tagging.rb`, modelo que relaciona las tags con los procedimientos, así se puede saber los tags de un procedimiento.

- **Procedure**: `procedure.rb`, ”Procedimiento” , modelo que contiene los datos de un procedimiento, sus atributo son:

* `local_prosecution_in_charge`: clave foránea a fiscalía local (LocalProsecution)
* `prosecutor_in_charge`: clave foránea al fiscal a cargo (Prosecutor)
* `police_unit_in_charge`: clave foránea a unidad policial (PoliceUnit)
* `police_in_charge`: clave foránea al policía a cargo (PoliceMan)
* `address`: direccion del hecho
* `story`: historia del hecho
* `creator`: clave foránea al creador del procedimiento (User)
* `involves_deceased`: booleano que señala si el procedimiento involucra fallecidos
* `state`: estado actual del procedimiento, puede ser:
* * 0: Abierto
* * 1: Cerrado
* * 2: Borrador
* `classification`: clasificación del procedimiento, puede ser:
* * 0: Flagrancia
* * 1: Orden de detención (ODP)
* * 2: Ambos


- **Prosecutor**: `prosecutor.rb`, “Fiscal” modelo que contiene a los fiscales, sus atributos son:
* `name`:(Nombre)
* `rut`: (Rut)
* `local_prosecution`: clave foránea a fiscalía local (LocalProsecution)

- **User**: `user.rb`, “Usuario”, modelo que contiene a los usuarios que ingresen al sistema, sus atributos son:
* `email`(correo de usuario) 
* `police_unit`: clave foránea a unidad policial (PoliceUnit)
* `prosecutor`: clave foránea al fiscal (Prosecutor)

- **Message**: `message.rb`, “Mensaje”, modelo que contiene los mensajes de los procedimientos, sus atributos:
* `user`: Clave foránea al usuario (User)
* `procedure`: Clave foránea al procedimiento (Procedure)

- **LocalProsecution**: `local_prosecution.rb`, “Fiscalía Local”, modelo que contiene a las fiscalías locales, sus atributos son:
* `name`:(Nombre)
* `regional_prosecution`: clave foránea al fiscal regional (RegionalProsecution)

- **RegionalProsecution**: `regional_prosecution.rb`, “Fiscalía Regional”, modelo que contiene a las fiscalías regionales, sus atributos son:
* `name`:(Nombre)
* `region`:(Región)

- **Notification**: `notification.rb`, “Notificación”, modelo que contiene las notificaciones del sistema, sus atributos:
* `user`: clave foránea al usuario (User)
* `seen`: booleano que muestra si la notificación ha sido vista o no. `True` = visto; `False` = No visto
* `notification_type`: tipo de notificación, puede ser:
* * 0: Llegó procedimiento creado al fiscal asignado
* * 1: Fiscal cerró un procedimiento
* * 2: Fiscal solicito más datos respecto a un procedimiento
* * 3: Carabinero respondió con más datos respecto a un procedimiento
* * 4: Fiscal editó un procedimiento 
* * 5: Has recibido un mensaje en un procedimiento

- **Prefecture**: `prefecture.rb`, “Región”, modelo que contiene las regiones, sus atributos son:
* `name`:(Nombre)
* `region`:(Región)

- **PoliceStation**: `police_station.rb`, “Comisaría”, modelo que contiene las comisarías, sus atributos son:
* `name `(Nombre)
* `prefecture `: Clave foránea a región (Prefecture)
* `police_type `: Tipo de comisaría, puede ser:
* * 1: Carabineros
* * 2: Brigada de investigación (PDI)
* * 10: Marítima

- **PoliceUnit**: `police_unit.rb`, “Unidad Policial”, modelo que contiene las unidades policiales.
Atributos:
* `name`:(Nombre)
* `police_station_id`: Clave foránea de comisaría (PoliceStation)

- **PoliceMan**: `police_man.rb`, “Policía”, modelo que contiene a los policías, sus atributos son:
* `rut`:(Rut)
* `badge`:(Número de Placa)
* `police_unit`: clave foránea a unidad policial (PoliceUnit)
