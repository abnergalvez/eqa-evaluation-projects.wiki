Aquí se definen los distinto estados según las entidades y usuarios que interaccionan

### Estados Acceso de Usuario


|Estado en sistema | Explicación |
|------------------|-------------|
|active| Usuario activo|
|inactive| Usuario inactivo|


### Estados General de Usuario


|Estado en sistema | Explicación |
|------------------|-------------|
|regular|Usuario activo normal|
|blacklist| Usuario activo pero en lista negra * (revisar justificación en comentarios,definir acciones y prohibiciones)|
|outstanding| Usuario activo destacado (ver justificación en comentarios)|
|awaiting_activation| Usuario inactivo en espera de activación |
|request_inactive| Usuario activo con petición de desactivarse de la base de datos y la selección/asignación |
|request_deletion| Usuario activo con petición de salir/ser borrado de la base de datos |

### Estados de Proyecto/Evaluación
|Estado en sistema | Explicación |
|------------------|-------------|
|unassigned| Proyecto sin asignar |
|assigned|Proyecto asignado|
|proposed_to_expert| Propuesto a experto|
|accepted_by_expert| Aceptado por el experto|
|rejected_by_expert| Rechazado por el experto con la opción de volverlo a "unassigned" |
|proposed_to_institution| Propuesto a la institución|
|accepted_by_institution| Aceptado por la institución|
|rejected_by_institution| Rechazado por la  institución * con la opción de reenviarlo si se **justifica** o volverlo a "unassigned"|
|in_evaluation| En evaluación /Enviado al experto |
|to_eqa_review| Evaluación recepcionada para revisar por eqa  |
|waiting_fix_eqa_review| Evaluación (revisada por eqa) con errores y enviada para corrección del experto  |
|to_institucion_review| Evaluación recepcionada para revisar por la institución (marcado antes de enviar a la institución)*|
|sent_for_institucion_review| Evaluación enviada para revisar por la institución|
|waiting_fix_institution_review| Evaluación (revisada por la institución) con errores y enviada para corrección del experto |
|acepted_by_institution| Aceptada y terminada por la institución |
|deleted_by_institution| Eliminada por la institución |


### Estados de Selección.
|Estado en sistema | Explicación |
|------------------|-------------|
|||
|||
|||

### Estados de Convocatoria/Evaluaciones.
|Estado en sistema | Explicación |
|------------------|-------------|
|open| Evaluaciones de convocatoria abierta|
|close| Evaluaciones de convocatoria cerrada|
|suspended| Evaluaciones de convocatoria cerrada|
