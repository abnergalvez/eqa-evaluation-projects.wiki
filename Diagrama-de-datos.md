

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
|project_code |código del proyecto usado por EQA, la institución y expertos para designación|
|eqa_code |código solo de uso por EQA |
|company_id |identificador usado por CORFO (no hay relación con otra entidad en esta BD)|
|benefited_company|Nombre de empresa beneficiada |
|dni_company|RUT o DNI de la empresa|
|name_project|Nombre del proyecto |
|general_goal|Objetivo General|
|specific_goal|Objetivos Específicos|
|collaborator1|Nombre de empresa colaboradora1|
|collaborator2|Nombre de empresa colaboradora2|
|collaborator3|Nombre de empresa colaboradora3|
|required_profile|Datos del perfil/usuario requerido para evaluar que están asociados con el titulo, sector, industria y especialidades|
|limit_days|Cantidad de días para realizar la evaluación|
|reception_date|Fecha de recepción del proyecto a evaluar por parte de EQA|
|final_acepted_institution_date|fecha de aceptación de la evaluación por parta de la institución|
|url_documentation|Link donde esta la documentación/memoria del proyecto|
|user_id|Identificador del usuario responsable (puede ser gestor o administrador solamente)|
|call_id|Identificador de la convocatoria asociada|

NOTA: .

### CALLS
| **Campos**|**Explicación**|
|-------|----------------------------------------------|
|name| Nombre de la convocatoria|
|description| Descripción de la convocatoria|
|institution| Institución encargada de la convocatoria (CORFO)|
|start_date_evaluation| fecha de inicia de la evaluación |
|end_date_evaluation| fecha de termino de la evaluación |
|status| estado (activo, inactivo, terminada, cerrada, suspendida, otros) |
|evaluation_guide_path| Guia de evaluación url interna|
|evaluation_guide_url| Guia de evaluación url externa |
|evaluation_guide_video| Guia de evaluación url video |
|type| Tipo de convocatoria (técnica, IDI, comite, otros)|

NOTA: .

### SELECTED (selección de expertos)
| **Campos**|**Explicación**|
|-------|----------------------------------------------|
|status | Estado de la selección (enviada_experto, enviada_institucion, reenviada_institucion, rechazada_experto_institucion, rechazada, aceptada_experto, aceptada_institucion)|
|justification| Texto de justificación en caso de rechazo de institución para reenviar a institución|
|expert_proposal_date | Fecha de propuesta al experto|
|expert_reply | Respuesta del experto a propuesta|
|expert_reply_date | Fecha de respuesta del experto|
|institution_proposal_date | Fecha de propuesta a la institución|
|institution_reply | Respuesta institución (SI/NO)|
|institution_reply_date |Fecha de respuesta institución|
|end_evaluation_date | Fecha de termino de la evaluación|
|send_documentation_expert_date |Fecha de envío de documentación/memoria al experto|
|project_id | Identificador del proyecto asociado|
|user_id |Identificador del usuario experto asociado|

NOTAS: 
* se podrían agregar mas datos para registrar el porque de los rechazos, se debe agregar una tabla con los documentos de evaluación y versiones.
* se debe agregar la fecha de cierre y aceptación de la institución de la evaluación.

### FOLLOW (Seguimiento)
| **Campos**|**Explicación**|
|-------|----------------------------------------------|
|selected_id|Identificador de selección del experto |
|email_follow_1_date|Fecha del 1er correo de seguimiento |
|email_follow_2_date|Fecha del 2do correo de seguimiento|
|email_follow_3_date|Fecha del 3er correo de seguimiento|

NOTA: se puede agregar el texto del correo de seguimiento para cada envío.


### FIRST_FIXES (Revisiones de Coordinador/Gestor)
| **Campos**|**Explicación**|
|-------|----------------------------------------------|
|selected_id|Identificador de selección del experto |
|eqa_revision_date|Fecha de revisión de coordinador eqa |
|error_detect_date|Fecha de detección de errores|
|email_error_detect_date|Fecha de envío de email para que el experto corrija la evaluación|
|expert_fixed_date|Fecha de evaluación corregida por el experto|
|number|numero de versión corrección (1,2,3,n)|

NOTA: se podría agregar el motivo/error encontrado para enviarse por correo al experto.

### FINAL_FIXES (Revisiones de Institucion)
| **Campos**|**Explicación**|
|-------|----------------------------------------------|
|selected_id|Identificador de selección del experto |
|institution_revision_date|Fecha de revisión de Institución|
|email_error_detect_date|Fecha de envío de email para que el experto corrija la evaluación|
|expert_fixed_date|Fecha de evaluación corregida por el experto|
|send_fixed_to_institution_date|Fecha de envió de evaluación corregida a la institución|
|number|numero de versión corrección (1,2,3,n)|

NOTA: 
* se podría agregar el motivo/error encontrado para enviarse por correo al experto.
* Se podrían juntar las entidades/tablas "Fixes" y dejarlas en una sola, indicando quien es el que revisa.

