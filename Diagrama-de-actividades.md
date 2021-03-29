```mermaid

sequenceDiagram
    participant MU as Municipio
    participant AP as SCAM
    participant ER as Encargado Regional
    participant EN as Encargado Nacional

loop inicio
    EN->>MU: convenio / resolución
    MU-->>EN: convenio / resolución / documentos para el registro
end

    EN->>AP: Crear etapas
    EN->>AP: Crear compromisos
    EN->>AP: Crear subcompromiso
    ER->>AP: Registrar municipio
    EN->>AP: Registrar municipio
    AP-->>MU: Envío de credenciales
    MU-->>AP: Subir documento o url

 EN-->>AP: revisión de documentos

 EN-->>AP: Tiempo de extensión para subida de documentos

 EN-->>AP: Subir auditorias periódicas

 EN->>AP: Cierre de proceso 

```