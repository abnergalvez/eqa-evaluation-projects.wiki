

<img src="https://github.com/abnergalvez/eqa-evaluation-projects/blob/develop/documentation/images/eqa-ev-data.png" width="1100">

# Diccionario de datos

### USERS

| **Campos**|**Explicacion**|
|-------|----------------------------------------------|
|id|Identificador correlativo utilizado para identificación|
|firstname|Nombres|
|lastname|Apellidos|
|use_name|Primer nombre o nombre de uso para envío de correos |
|surname|Apellido paterno o de uso para envío de correos|
|eqaid| Identificador de eqa, según tabla oficial|
|dni| RUT o DNI según corresponda|
|sex| m (male), f (female) el cual servirá para el trato (a/o) en el envío de correos |
|email| Correo electrónico principal para envío de correos y acceso a la plataforma |
|password| Contraseña para acceso a la plataforma |
|email_secondary| Correo electrónico secundario |
|phone| Teléfono |
|address| Dirección completa|
|city| Ciudad donde reside |
|country|Pais donde reside|
|profession| Nombre de profesión |
|work_institution| Nombre de institución donde trabaja |
|deparment| Nombre de departamento o sección donde trabaja|
|degree| Nombre del cargo o responsabilidad que desempeña|
|year_experience| Cantidad de años de experiencia |
|cv_path| Link donde se encuentra el Curriculum |
|type_evaluator| Tipo de evaluador (nacional o internacional) |
|type_evaluation| Tipo de evaluación (Solución/tecnología, Método/Industria,Equipo/Capacidades,Modelo de negocio|
|idi_proyect_experience| Ha participado en evaluaciones I+D (si/no)|
|technical_proyect_experience| Ha participado en evaluaciones técnicas (si/no)|
|e-evalua_added|alta en E-valua (si/no)|
|status| Estados (activo,destacado, inactivo, quiere_ser_borrado, lista_negra, otros por definir) |
|comments| comentarios importantes|
|month_available| meses disponibles separados por comas (,)|
|register_at|fecha de registro|
|sector_id| identificador del sector al que pertenece|
|industry_id|identificador de la industria a la que pertenece|
|account_id| identificador de datos de cuenta bancaria |
|role_id| identificador de rol (administrador, evaluador, gestor, visualizador, institución)|

NOTAS:
 
* La agregación de otros campos o cambios debe ser examinada según lo requerido.
* La mayoria de los campos pueden ser NULOS, solo son obligatorios los necesarios para tener una cuenta.

### ROLES
| **Campos**|**Explicación**|
|-------|----------------------------------------------|
|name|Nombre del rol (administrador, evaluador, gestor, visualizador, institución)|
|description| descripción del rol y privilegios que tiene|

### SECTORS
| **Campos**|**Explicación**|
|-------|----------------------------------------------|
|name|Nombre del sector económico (PRIMARIO, SECUNDARIO, TERCIARIO)|

### INDUSTRIES
| **Campos**|**Explicación**|
|-------|----------------------------------------------|
|name|Nombre de la industria o sector temático (Biología, Bioquímica, etc...)|

NOTA: se deben unificar las industrias repetidas y limpiar datos.

### SPECIALITIES
| **Campos**|**Explicación**|
|-------|----------------------------------------------|
|name|Nombre de la especialidad profesional |
|user_id| identificador asociado al usuario|

NOTA: el usuario puede tener muchas especialidades que también puede tener otro usuario.

### ACCOUNTS
| **Campos**|**Explicación**|
|-------|----------------------------------------------|
|bank_code |código del banco|
|bank_name|Nombre del banco|
|account_number|Numero de cuenta|

NOTA: se debe agregar el tipo de cuenta (Corriente, Vista, Ahorro).

### PROJECTS (a evaluar)
| **Campos**|**Explicación**|
|-------|----------------------------------------------|
|bank_code |código del banco|
|bank_code |código del banco|
|bank_code |código del banco|
|bank_code |código del banco|
|bank_code |código del banco|
|bank_code |código del banco|
|bank_code |código del banco|
|bank_code |código del banco|
|bank_code |código del banco|

NOTA: se debe agregar el tipo de cuenta (Corriente, Vista, Ahorro).


