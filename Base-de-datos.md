#  Entidades

## Faltas
- [TipoAusencia](https://github.com/ET12DE1Computacion/Secretaria/wiki/Base-de-datos#tipoausencia)
- [TipoFalta](https://github.com/ET12DE1Computacion/Secretaria/wiki/Base-de-datos#tipofalta)
- [Falta](https://github.com/ET12DE1Computacion/Secretaria/wiki/Base-de-datos#falta)
- [AsistenciaCurso](https://github.com/ET12DE1Computacion/Secretaria/wiki/Base-de-datos#asistenciacurso)

## Datos Personales
- [TipoDocumento](https://github.com/ET12DE1Computacion/Secretaria/wiki/Base-de-datos#tipodocumento)
- [Nacionalidad](https://github.com/ET12DE1Computacion/Secretaria/wiki/Base-de-datos#nacionalidad)
- [Domicilio](https://github.com/ET12DE1Computacion/Secretaria/wiki/Base-de-datos#domicilio)
- [Localidad](https://github.com/ET12DE1Computacion/Secretaria/wiki/Base-de-datos#localidad)
- [Persona](https://github.com/ET12DE1Computacion/Secretaria/wiki/Base-de-datos#persona)

## Secretaría
- [Seguimiento](https://github.com/ET12DE1Computacion/Secretaria/wiki/Base-de-datos#seguimiento)
- [AptoMedico](https://github.com/ET12DE1Computacion/Secretaria/wiki/Base-de-datos#aptomedico)
- [Alumno](https://github.com/ET12DE1Computacion/Secretaria/wiki/Base-de-datos#alumno)
- [Cursada](https://github.com/ET12DE1Computacion/Secretaria/wiki/Base-de-datos#cursada)
- [Curso](https://github.com/ET12DE1Computacion/Secretaria/wiki/Base-de-datos#curso)

## DER (Diagrama Entidad Relación)
![](https://github.com/ET12DE1Computacion/Secretaria/blob/master/docs/DER.png)

***

# Faltas

## TipoAusencia
En esta tabla se almacenan los tipos de ausencias que se refiere a las llegadas tarde, ausencia con presencia, etc.
#### Atributos
- **idTipoAusencia:** Es el atributo con la que se identifica la ausencia, este atributo es la PK de esta tabla y es un TINYINT o un byte en la clase.
- **tipoAusencia:** Es el tipo de ausencia que puede tener el alumno, este atributo es un VARCHAR de 30 caracteres y seria un string en la clase.
- **falta:** Es la falta expresada en decimales o enteros y este atributo seria un FLOAT en la clase y en la tabla .

## Falta
En esta tabla se almacenan las faltas del alumno y almacenando: la fecha de la falta, el tipo de falta, si esta justificada, el tipo de ausencia y el legajo del alumno.
#### Atributos
- **folio:** Es el atributo con el cual se identificara al folio, es una pfK y debe ser un TINYINT en la tabla y un BYTE en la clase.
- **libro:** Es el atributo con el cual identificaremos al libro, es una pfK y debe ser un SMALLINT en la tabla y un SHORT en la clase.
- **idTipoFalta:** Es el atributo con el cual se identificara al tipo de falta. es una pfK y debe ser un TINYINT en la tabla y un BYTE en la clase.
- **idTipoAusencia:** Es el atributo que identifica el tipo de ausencia, esta es una FK y debe ser un TINYINT en la tabla y un BYTE en la clase.
- **fecha:** Es la fecha de la falta. esta es una PK y debe ser un DATE en la tabla y un Datetime en la clase.
- **idCurso:** Es el atributo con le cual se identificara al curso, este es una FK y debe ser TINYINT en la tabla y un byte en la clase.
- **valorFalta:** Es la falta expresada con un valor numerico flotante tanto en la tabla como en la clase.
- **justificada:** Esta expresa si la falta esta justificada o no.
#### Relaciones
- **idTipoFalta:** Es una pfK en esta tabla y una PK en la tabla Alumno.
- **idTipoAusencia:** Es una FK en esta tabla y una PK en la tabla TipoAusencia.
- **libro:** Es una pfK en esta tabla y una PK en la tabla Alumno.
- **folio:** Es una pfK en esta tabla y una PK en la tabla Alumno.
- **idCurso:** es una FK en esta tabla y una PK en la tabla Curso.

## TipoFalta
En esta tabla se almacena los tipos de falta esto se refiere a que materia falto el alumno.
#### Atributos
- **idTipoFalta:** Es el atributo que identifica el tipo de falta, es una PK y y debe ser un TINYINT en la tabla y un BYTE en la clase.
- **tipoFalta:** Es el atributo que expresa la falta, este atributo es un VARCHAR de 20 caracteres y seria un string en la clase.

## AsistenciaCurso
En esta tabla se almacena las asistencias tomadas en el curso a los alumnos.
#### Atributos
- **idCurso:** Es el atributo que identifica al curso, este es una pfK y debe ser un TINYINT en la tabla y un BYTE en la clase.
- **fecha:** Es el atributo que contiene la fecha en la que se tomo lista. esta es una PK y debe ser un DATE en la tabla y un Datetime en la clase esta debe ser modificada para almacenar solo la facha sin las horas.
- **idTipoFalta:** Es el atributo que contiene si falto o no falto, este es una pfK y debe ser un TINYINT en la tabla y un BYTE en la clase.
#### Relaciones
- **idCurso:** Es una pfK en esta tabla, y es PK en la tabla Curso.
- **idTipoFalta:** Es un pfK en esta tabla, y es PK en la tabla de tipoFalta. 

# Datos Personales

## TipoDocumento
En esta tabla se almacena el tipo de documento que posee la persona.
#### Atributos
- **idTipoDocumento:** Es el atributo que contiene el documento expresado con valor numérico del alumno, este es una PK y debe ser un TINYINT en la tabla y un BYTE en la clase.
- **tipoDocumento:** Es el atributo que representa si el documento es un pasaporte, DNI, Etc, este debe ser un VARCHAR de 45 caracteres y seria un string en la clase.

## Nacionalidad
En esta tabla se almacena la nacionalidad de los alumnos.
#### Atributos
- **idNacionalidad:** Es el atributo que identifica la nacionalidad, esta es una PK y debe ser un TINYINT en la tabla y un BYTE en la clase.  
- **Nacionalidad:** Es el atributo que contiene la nacionalidad, esta debe ser un VARCHAR de 45 caracteres y seria un string en la clase.

## Domicilio
En esta tabla contiene el lugar en el que esta actualmente viviendo la persona el domicilio.
#### Atributos
- **idDomicilio:** Es el atributo que identifica el Domicilio, este es una PK y debe ser un INTEGER en la tabla y un INT16 en la clase.
- **calle:** Es el atributo que contiene la calle en la que esta ubicado el domicilio, este debe ser un VARCHAR de 45 caracteres y seria un string en la clase.
- **altura:** Es el atributo que contiene la Altura en la que esta ubicado el domicilio, este debe ser un INTEGER UNSIGNED en la tabla y debe ser un INT16 en la clase.
- **piso:** Es el atributo que indica el piso del departamento de la persona, este debe ser TINYINT UNSIGNED en la tabla y un BYTE en la clase.  
- **departamento:** Es el atributo que contiene el departamento de la persona, este es un CHAR de 3 caracteres en la tabla y en la clase.
- **codigoPostal:** Es el atributo que contiene el código postal del domicilio, este es un CHAR de 8 caracteres en la tabla y en la clase. 
- **observacion:** Especificación del domicilio en casos puntuales, este es un VARCHAR de 60 caracteres en la tabla y un string en la clase.
- **idLocalidad:** Es el atributo que identifica la localidad del alumno, esta es una FK y debe ser un TINYINT en la tabla y un BITY en la clase.
#### Relaciones
- **idLocalidad** Es el FK de esta tabla, y el PK de la tabla localidad.

## Localidad
En esta tabla contiene La localidad en la que se encuentra el domicilio de la persona.
#### Atributos
- **idLocalidad:** Es el atributo que identifica la localidad, esta es una PK y debe ser un TINYINT en la tabla y un BYTE en la calse.
- **localidad:** Es el atributo que contiene la localidad, este debe ser un VARCHAR de 45 caracteres y un STRING en la clase.

## Persona
En esta tabla representa a una individuo de la raza humana.
#### Atributos
- **idTipoDocumento:** Es el atributo que identifica al tipo de documento, esta es una pfK y debe ser un TINYINT en la tabla y un BYTE en la calse.
- **nrDocumento:** Es el atributo que contiene el numero d documento, esta es la PK y debe ser un INTEGER en la tabla y debe ser un INT16 en la clase.  
- **idNacionalidad:** Es el atributo que identifica la nacionalidad de la persona, es una FK y debe ser un TINYINT en la tabla y un BYTE en la calse.
- **nombre:** Es el atributo que contiene el nombre de la persona, esta debe ser un VARCHAR de 45 caracteres en la tabla y un string en la clase. 
- **apellido:** Esel atributo que contiene el apellido de la persona, esta debe ser un VARCHAR de 45 caracteres en la tabla y un string en la clase.  
- **nacimiento:** Es el atributo que contiene la fecha del nacimiento de la persona, esta debe ser un DATE en la tabla y un Datetime en la clase esta debe ser modificada para almacenar solo la facha sin las horas.
- **telefono1:** Es el  numero telefónico de la persona, este debe ser es un BIGINT en la tabla y un LONG en la clase.
- **telefono2:** Es otro numero telefónico de la persona, este debe ser es un BIGINT en la tabla y un LONG en la clase. 
- **mail:** Es mail de la persona, este deber ser un VARCHAR de 60 caracteres en la tabla y un string en la clase.
- **idDomicilio:** es el atributo que identifica el domicilio de la persona, esta es una FK y debe ser un INTEGER en la tabla y debe ser un INT16 en la clase.  
#### Relaciones
- **idTipoDocumento** Es una pfK de esta tabla, y una PK de la tabla tipoDocumento.
- **idDomicilio** Es un FK en esta tabla, y una PK de la tabla Domicilio.
- **idNacionalidad** Es una FK en esta tabla,y una PK en la tabla Ncionalidad.

# Secretaria

## Seguimiento
En esta tabla almacena los eventos del alumno ejemplo un apercibimiento, un premio recibido por participar en una feria de ciencias.
#### Atributos
- **folio:** Es el atributo con el cual se identificara al folio del alumno, es una pfK y debe ser un TINYINT UNSIGNED en la tabla y un BYTE en la clase.
- **libro:** Es el atributo con el cual identificaremos al libro del alumno, es una pfK y debe ser un SMALLINT UNSIGNERD en la tabla y un SHORT en la clase.
- **observacion:** Es el atributo que contiene la descripción del evento del alumno, este debe ser un VARCHAR 250 caracteres en la tabla y un STRING en la clase.
- **fecha:** Es el atributo que contiene la fecha del seguimiento, esta deber ser un DATE en la tabla y un DATETIME en la clase.
#### Relaciones
- **libro:** Esta es una pfK en esta tabla y una PK en la tabla Alumno.
- **folio:** Esta es una pfK en esta tabla y una PK en la tabla Alumno.

## AptoMedico
En esta tabla representa el apto medico del alumno .
#### Atributos
- **folio:** Es el atributo con el cual se identificara al folio del alumno, es una pfK y debe ser un TINYINT UNSIGNED en la tabla y un BYTE en la clase.
- **libro:** Es el atributo con el cual identificaremos al libro del alumno, es una pfK y debe ser un SMALLINT UNSIGNERD en la tabla y un SHORT en la clase.
- **vencemiento:** Es el atributo que contiene la fecha de vencimiento del apto medico.
#### Relaciones
- **libro:** Esta es una pfK en esta tabla y una PK en la tabla Alumno.
- **folio:** Esta es una pfK en esta tabla y una PK en la tabla Alumno.

## Alumno
En esta tabla representa a un alumno.
#### Atributos
- **idTipoDocumento:** Es el atributo que identifica al alumno, esta es una FK y debe ser un SMALLINT UNSIGNED en la tabla y un SHORT en la clase.
- **nroDocumento:** Es el atributo que identificara el numero de documento de la persona, este es una FK y debe ser un INTEGER en la tabla y debe ser un INT16 en la clase.
- **idCursoActual:** Es el atributo que identifica al curso actual del alumno, esta es una FK y debe ser un TINYINT en la tabla y un BYTE en la clase.
- **folio:** Es el atributo con el cual se identificara al folio del alumno, es una PK y debe ser un TINYINT UNSIGNED en la tabla y un BYTE en la clase.
- **libro:** Es el atributo con el cual identificaremos al libro del alumno, es una PK y debe ser un SMALLINT UNSIGNERD en la tabla y un SHORT en la clase.
#### Relaciones
- **idTipoDocumento:** Esta es una FK en esta tabla y una PK en la tabla TipoDocumento.
- **nroDocumento:** Esta es una FK en esta tabla y una PK en la tabla Persona.
- **idCursoActual:** Esta es una FK en esta tabla y una PK en la tabla Curso.


## Cursada
En esta tabla almacena los cursos por los cuales paso el alumno.
#### Atributos
- **folio:** Es el atributo con el cual se identificara al folio del alumno, es una pfK y debe ser un TINYINT UNSIGNED en la tabla y un BYTE en la clase.
- **libro:** Es el atributo con el cual identificaremos al libro del alumno, es una pfK y debe ser un SMALLINT UNSIGNERD en la tabla y un SHORT en la clase.
- **Inscripcion:** Es el atributo que representa la fecha de cursada, esta es la PK y debe ser un DATE en la tabla y un DateTIME en la clase.
- **idCurso:** Es el atributo que identifica al curso. esta es la FK y debe ser UN TINYINT en la tabla y un BYTE en la clase.
- **cicloElectivo:** Es el ciclo electivo en el que cursa el alumno, esta debe ser un SMALLINT en la tabla Y un SHORT en la clase.
#### Relaciones
- **libro:** Esta es una pfK en esta tabla y una PK en la tabla Alumno.
- **folio:** Esta es una pfK en esta tabla y una PK en la tabla Alumno.
- **Idcurso** Es una FK de la tabla, y la PK de la tabla Curso.

## Curso
Esta tabla Representa un curso.
#### Atributos
- **idCurso:** Es el atributo que identifica el curso, esta es una PK y debe ser un TINYINT en la tabla y un BYTE en la clase.
- **anio:** Es el atributo que representa el año del curso. este atributo debe ser un TINYINT UNSIGNED en la tabla y un BYTE en la clase.
- **division:** Es el atributo que representa la división del curso, este atributo debe ser un TINYINT UNSIGNED en la tabla y un BYTE en la clase.