#  Entidades

## Faltasssss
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
- [Tutor](https://github.com/ET12DE1Computacion/Secretaria/wiki/Base-de-datos#tutor)
- [TipoTutor](https://github.com/ET12DE1Computacion/Secretaria/wiki/Base-de-datos#tipotutor)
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
- **legajo:** Es el atributo con el que identifica el legajo del alumno.
- **idTipoFalta:** Es el atributo que identifica el tipo de falta.
- **idTipoAusencia:** Es el atributo que identifica el tipo de ausencia.
- **fecha:** Es la fecha de la falta.
- **falta:** Es la falta expresada con valor numerico.
- **justificada:** Expresa si la falta esta justificada o no.
#### Relaciones
- **Legajo:** Es una FK en esta tabla, y PK en la tabla de alumnos.
- **idTipoFalta:** Es una FK en esta tabla, y PK en la tabla tipoFalta. 
- **idTipoAusencia:** Es una FK en esta tabla, y una PK en la tabla tipoAusencia.

## TipoFalta
En esta tabla se almacena los tipos de falta esto se refiere a que materia falto el alumno.
#### Atributos
- **idTipoFalta:** Es el atributo que identifica el tipo de falta.
- **tipoFalta:** Es el atributo que expresa la falta.

## AsistenciaCurso
En esta tabla se almacena las asistencias tomadas en el curso a los alumnos.
#### Atributos
- **idCurso:** Es el atributo que identifica al curso.
- **fecha:** Es el atributo que contiene la fecha en la que se tomo lista.
- **idTipoFalta:** Es el atributo que contiene si falto o no falto.
#### Relaciones
- **idCurso:** Es una FK en esta tabla, y es PK en la tabla Curso.
- **idTipoFalta:** Es un FK en esta tabla, y es PK en la tabla de tipoFalta. 


# Datos Personales
## TipoDocumento
En esta tabla se almacena el tipo de documento que posee la persona.
#### Atributos
- **idTipoDocumento:** Es el atributo que contiene el documento expresado con valor numérico.
- **tipoDocumento:** Es el atributo que representa si el documento es un pasaporte, DNI, Etc.

## Nacionalidad
En esta tabla se almacena la nacionalidad de los alumnos.
#### Atributos
- **idNacionalidad:** Es el atributo que identifica la nacionalidad.
- **Nacionalidad:** Es el atributo que contiene la nacionalidad.

## Domicilio
En esta tabla contiene el lugar en el que esta actualmente viviendo la persona el domicilio.
#### Atributos
- **idDomicilio:** Es el atributo que identifica el Domicilio.
- **calle:** Es el atributo que contiene la calle en la que esta ubicado el domicilio.
- **altura:** Es el atributo que contiene la Altura en la que esta ubicado el domicilio .
- **piso:** Es el atributo que indica el piso del departamento de la persona.
- **departamento:** Es el atributo que contiene el departamento de la persona.
- **codigoPostal:** Es el atributo que contiene el código postal del domicilio. 
- **observacionDomicilio:** Especificación del sub domicilio en casos puntuales.
- **idLocalidad:** Es el atributo que identifica la localidad.
#### Relaciones
- **idLocalidad** Es el FK de esta tabla, y el PK de la tabla localidad.

## Localidad
En esta tabla contiene La localidad en la que se encuentra el domicilio de la persona.
#### Atributos
- **idLocalidad:** Es el atributo que identifica la localidad.
- **localidad:** Es el atributo que contiene la localidad.

## Persona
En esta tabla representa a una individuo de la raza humana.
#### Atributos
- **idPersona:** Es el atributo que identifica a la persona.
- **idTipoDocumento:** Es el atributo que identifica al tipo de documento.
- **nmrDocumento:** Es el atributo que contiene el numero d documento .
- **idNacionalidad:** Es el atributo que identifica la nacionalidad de la persona.
- **idDominioMail:** Es el atributo que identifica el dominio del mail de la persona.
- **nombre:** Es el atributo que contiene el nombre de la persona. 
- **apellido:** Esel atributo que contiene el apellido de la persona.
- **nacimiento:** Es el atributo que contiene la fecha del nacimiento de la persona.
- **telefono1:** Es el  numero telefónico de la persona.
- **telefono2:** Es otro numero telefónico de la persona.
- **mail:** Es mail de la persona.
- **idDomicilio:** es el atributo que identifica el domicilio
#### Relaciones
- **idTipoDocumento** Es una FK de esta tabla, y el PK de la tabla tipoDeDocumento.
- **idDomicilio** Es un FK en esta tabla, y el PK de la tabla Domicilio.
- **idDominioMail** Es una FK en esta tabla, y el PK de la tabla dominioMail.
- **idNacionalidad** Es una FK en esta tabla,y PK en la tabla Ncionalidad.

# Secretaria
## Seguimiento
En esta tabla almacena los eventos del alumno ejemplo un apercibimiento, un premio recibido por participar en una feria de ciencias.
#### Atributos
- **idObservacion:** Es el atributo que identifica la observación.
- **legajo:** Es el atributo que contiene el legajo.
- **observacion:** Es el atributo que contiene la descripción del evento del alumno .
- **fecha:** Es el atributo que contiene la fecha.
#### Relaciones
- **legajo** Es la FK de la tabla, y la PK de la tabla Alumno.

## AptoMedico
En esta tabla representa el apto medico del alumno .
#### Atributos
- **idApto:** Es el atributo que identifica el Apto medico.
- **legajo:** Es el atributo que contiene el legajo.
- **presentacion:** Es el atributo contiene la fecha en la que el alumno presento el apto medico.
- **vencemiento:** Es el atributo que contiene la fecha de vencimiento del apto medico.
- **observación:** Es el atributo que indica si el alumno posee alguna impedimento que lo limite a la hora de hacer ed.fisica.
#### Relaciones
- **legajo** Es la FK de la tabla, y la PK de la tabla Alumno.

## Tutor
En esta tabla representa al tutor.
#### Atributos
- **idPersona:** Es el atributo que identifica a la persona.
- **legajo:** Es el atributo que contiene el legajo.
- **idTipoTutor:** Es el atributo identifica al tutor.
#### Relaciones
- **legajo** Es una FK de la tabla, y la PK de la tabla Alumno.
- **IdPersona** Es una FK de la tabla, y la PK de la tabla Persona.
- **idTipoTutor** es una FK de la tabla, y la PK de la tabla tipoTutor.

## tipoTutor
En esta tabla representa el tipo de tutor.
#### Atributos
- **tipoTutor:** Es el atributo que contiene al tutor legal del alumno.
- **idTipoTutor:** Es el atributo identifica al tutor.

## Alumno
En esta tabla representa a un alumno.
#### Atributos
- **legajo:** Es el atributo que representa el legajo del alumno.
- **idPersona:** Es el atributo identifica a la persona.
- **idCursoActual:** Es el atributo que identifica al curso actual.
- **libro:** Es el libro en la que se encuentra el alumno.
- **folio:** Es la hoja en la que se encuentra el alumno
#### Relaciones
- **IdPersona** Es la FK de la tabla, y la PK de la tabla Persona.

## Cursada
En esta tabla almacena los cursos por los cuales paso el alumno.
#### Atributos
- **legajo:** Es el atributo que representa el legajo del alumno.
- **fecha:** Es el atributo que representa la fecha de cursada.
- **idCurso:** Es el atributo que identifica al curso.
- **cicloElectivo:** Es el ciclo electivo en el que cursa el alumno.
#### Relaciones
- **legajo** Es una FK de la tabla, y la PK de la tabla Alumno.
- **Idcurso** Es una FK de la tabla, y la PK de la tabla Curso.

## Curso
Esta tabla Representa un curso.
#### Atributos
- **idCurso:** Es el atributo que identifica el curso.
- **anio:** Es el atributo que representa el año del curso.
- **division:** Es el atributo que representa la división del curso.