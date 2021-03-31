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
|expert_proposed_to_institution| Propuesto a la institución|
|expert_accepted_by_institution| Aceptado por la institución|
|expert_rejected_by_institution| Rechazado por la  institución * con la opción de reenviarlo si se **justifica** o volverlo a "unassigned"|
|in_evaluation| En evaluación /Enviado al experto |
|eval_to_eqa_review| Evaluación recepcionada para revisar por eqa  |
|eval_waiting_fix_eqa_review| Evaluación (revisada por eqa) con errores y enviada para corrección del experto  |
|eval_to_institucion_review| Evaluación recepcionada para revisar por la institución (marcado antes de enviar a la institución)*|
|eval_sent_for_institucion_review| Evaluación enviada para revisar por la institución|
|eval_waiting_fix_institution_review| Evaluación (revisada por la institución) con errores y enviada para corrección del experto |
|eval_acepted_by_institution| Evaluación  aceptada y terminada por la institución |
|eval_observed_by_institution| Evaluación observada, donde se detectaron error por la institución |
|eval_deleted_by_institution| Evaluación eliminada por la institución |



### Estados de Convocatoria/Evaluaciones.
|Estado en sistema | Explicación |
|------------------|-------------|
|open| Evaluaciones de convocatoria abierta|
|close| Evaluaciones de convocatoria cerrada|
|suspended| Evaluaciones de convocatoria cerrada|
