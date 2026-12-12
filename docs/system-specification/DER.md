# Diagrama Entidad-Relación (DER) - Sistema Florhema

## 1. Diagrama Visual (Mermaid)

```mermaid
erDiagram
    %% ==========================================
    %% MÓDULO DE TÉCNICOS Y USUARIOS
    %% ==========================================
    TECNICOS {
        int id PK
        string dni
        string nombre
        string apellido
        string matricula
        boolean activo
    }

    ROLES {
        int id PK
        string nombre
    }

    USUARIOS {
        int id PK
        string username
        string email
        string password_hash
        int id_rol FK
        int id_tecnico FK
    }

    TECNICOS ||--o| USUARIOS : "posee cuenta"
    ROLES ||--o{ USUARIOS : "asigna"

    %% ==========================================
    %% MÓDULO DE PERSONAS Y UBICACIÓN
    %% ==========================================
    PROVINCIAS {
        int id PK
        string nombre
    }

    CIUDADES {
        int id PK
        string nombre
        string codigo_postal
        int id_provincia FK
    }

    DOMICILIOS {
        int id PK
        string calle
        string numero
        string piso
        string departamento
        int id_ciudad FK
    }

    GYF {
        int id PK
        string grupo
        string factor
    }

    PERSONAS {
        int id PK
        string dni
        string nombre
        string apellido
        date fecha_nacimiento
        string lugar_nacimiento
        int id_direccion FK
        int id_grupo_factor FK
    }

    PROVINCIAS ||--o{ CIUDADES : "contiene"
    CIUDADES ||--o{ DOMICILIOS : "ubica"
    DOMICILIOS ||--o{ PERSONAS : "reside en"
    GYF ||--o{ PERSONAS : "clasifica"

    %% ==========================================
    %% MÓDULO DE DONACIONES Y SEROLOGÍA
    %% ==========================================
    DONACIONES {
        int id PK
        float peso
        string tension_arterial
        float hemoglobina
        date fecha
        boolean voluntario
        boolean reposicion
        boolean autoexcluido
        string observaciones
        int id_persona FK
        int id_tecnico FK
    }

    SEROLOGIAS {
        int id PK
        date fecha
        time hora
        string observaciones
        int id_tecnico FK
    }

    SEROLOGIA_DONACIONES {
        int id PK
        int id_serologia FK
        int id_donacion FK
    }

    DETERMINACIONES_SEROLOGICAS {
        int id PK
        string nombre
    }

    SEROLOGIA_RESULTADOS {
        int id PK
        string resultado
        string valor
        string unidad
        string observacion
        int id_serologia FK
        int id_determinacion_serologica FK
    }

    PERSONAS ||--o{ DONACIONES : "realiza"
    TECNICOS ||--o{ DONACIONES : "registra"
    TECNICOS ||--o{ SEROLOGIAS : "realiza"
    DONACIONES ||--o{ SEROLOGIA_DONACIONES : "se analiza en"
    SEROLOGIAS ||--o{ SEROLOGIA_DONACIONES : "corresponde a"
    SEROLOGIAS ||--o{ SEROLOGIA_RESULTADOS : "detalla"
    DETERMINACIONES_SEROLOGICAS ||--o{ SEROLOGIA_RESULTADOS : "define"

    %% ==========================================
    %% MÓDULO DE INMUNOHEMATOLOGÍA (PCI / PCD)
    %% ==========================================
    PCI {
        int id PK
        date fecha
        time hora
        string observaciones
        int id_tecnico FK
    }

    PCI_DONACIONES {
        int id PK
        int id_pci FK
        int id_donacion FK
    }

    ANTIGENO {
        int id PK
        string nombre
    }

    PCI_RESULTADO {
        int id PK
        string resultado
        string intensidad
        string observacion
        int id_pci FK
        int id_antigeno FK
    }

    PCD {
        int id PK
        date fecha
        time hora
        string observaciones
        int id_tecnico FK
    }

    DETERMINACION_PCD {
        int id PK
        string nombre
    }

    PCD_RESULTADO {
        int id PK
        string resultado
        string valor
        string unidad
        string observacion
        int id_pcd FK
        int id_determinacion_pcd FK "Sugerida"
    }

    DONACIONES ||--o{ PCI_DONACIONES : "requiere"
    TECNICOS ||--o{ PCI : "realiza"
    TECNICOS ||--o{ PCD : "realiza"
    PCI ||--o{ PCI_DONACIONES : "evalúa"
    PCI ||--o{ PCI_RESULTADO : "arroja"
    ANTIGENO ||--o{ PCI_RESULTADO : "detecta"
    PCD ||--o{ PCD_RESULTADO : "arroja"
    DETERMINACION_PCD ||--o{ PCD_RESULTADO : "clasifica (implícita)"

    %% ==========================================
    %% MÓDULO GESTANTES Y RECIÉN NACIDOS
    %% ==========================================
    ESTUDIOS_INMUNOHEMATOLOGICOS_GESTANTES {
        int id PK
        string numero
        date fecha
        int id_persona FK
        int id_tecnico FK
    }

    PCI_INMUNOHEMATOLOGICOS_GESTANTES {
        int id PK
        int id_pci FK
        int id_estudios_inmunohematologicos_gestantes FK
    }

    ESTUDIOS_INMUNOHEMATOLOGICOS_RN {
        int id PK
        string numero
        date fecha
        string rn
        string dni
        int id_madre FK
        int id_grupo_factor FK
        string IP_anti_D
        int id_pcd FK
        int id_pci FK
        string observaciones
        int id_tecnico FK
    }

    PERSONAS ||--o{ ESTUDIOS_INMUNOHEMATOLOGICOS_GESTANTES : "gestante"
    TECNICOS ||--o{ ESTUDIOS_INMUNOHEMATOLOGICOS_GESTANTES : "realiza"
    ESTUDIOS_INMUNOHEMATOLOGICOS_GESTANTES ||--o{ PCI_INMUNOHEMATOLOGICOS_GESTANTES : "asocia"
    PCI ||--o{ PCI_INMUNOHEMATOLOGICOS_GESTANTES : "vincula"
    PERSONAS ||--o{ ESTUDIOS_INMUNOHEMATOLOGICOS_RN : "madre (id_madre)"
    TECNICOS ||--o{ ESTUDIOS_INMUNOHEMATOLOGICOS_RN : "realiza"
    GYF ||--o{ ESTUDIOS_INMUNOHEMATOLOGICOS_RN : "grupo/factor RN"
    PCD ||--o{ ESTUDIOS_INMUNOHEMATOLOGICOS_RN : "evalúa PCD"
    PCI ||--o{ ESTUDIOS_INMUNOHEMATOLOGICOS_RN : "evalúa PCI"

    %% ==========================================
    %% MÓDULO SANGRÍAS TERAPÉUTICAS Y TRANSFUSIONES
    %% ==========================================
    OBRA_SOCIAL {
        int id PK
        string nombre
    }

    MEDICOS {
        int id PK
        string nombre
    }

    SANGRIAS_TERAPEUTICAS {
        int id PK
        string diagnostico
        string extraccion
        string reposicion
        int id_persona FK
        int id_obra_social FK
        int id_medico FK
        int id_tecnico FK
    }

    FENOTIPOS {
        int id PK
        string nombre
    }

    TIPO_TRANSFUSION {
        int id PK
        string nombre
    }

    TRANSFUSIONES {
        int id PK
        string numero_o_lote
        string RT
        string tolerancia
        string pci
        string pcd
        string anticuerpo
        int id_fenotipo_1 FK
        int id_grupo_factor FK
        int id_fenotipo_2 FK
        int id_tipo_transfusion FK
        int id_tecnico FK
    }

    PERSONAS ||--o{ SANGRIAS_TERAPEUTICAS : "paciente"
    OBRA_SOCIAL ||--o{ SANGRIAS_TERAPEUTICAS : "cubre"
    MEDICOS ||--o{ SANGRIAS_TERAPEUTICAS : "indica"
    TECNICOS ||--o{ SANGRIAS_TERAPEUTICAS : "realiza"
    FENOTIPOS ||--o{ TRANSFUSIONES : "fenotipo 1"
    FENOTIPOS ||--o{ TRANSFUSIONES : "fenotipo 2"
    GYF ||--o{ TRANSFUSIONES : "grupo/factor"
    TIPO_TRANSFUSION ||--o{ TRANSFUSIONES : "categoriza"
    TECNICOS ||--o{ TRANSFUSIONES : "realiza"

    %% ==========================================
    %% MÓDULO DE ARCHIVOS ADJUNTOS
    %% ==========================================
    ARCHIVOS {
        int id PK
        string nombre_archivo
        string tipo_mime
        string extension
        int tamanio_bytes
        string ruta_almacenamiento
        string descripcion
        datetime subido_en
        int id_tecnico FK
    }

    DONACION_ARCHIVOS {
        int id PK
        int id_donacion FK
        int id_archivo FK
    }

    SEROLOGIA_ARCHIVOS {
        int id PK
        int id_serologia FK
        int id_archivo FK
    }

    PCI_ARCHIVOS {
        int id PK
        int id_pci FK
        int id_archivo FK
    }

    TRANSFUSION_ARCHIVOS {
        int id PK
        int id_transfusion FK
        int id_archivo FK
    }

    SANGRIA_ARCHIVOS {
        int id PK
        int id_sangria_terapeutica FK
        int id_archivo FK
    }

    ESTUDIO_GESTANTE_ARCHIVOS {
        int id PK
        int id_estudio_gestante FK
        int id_archivo FK
    }

    ESTUDIO_RN_ARCHIVOS {
        int id PK
        int id_estudio_rn FK
        int id_archivo FK
    }

    TECNICOS ||--o{ ARCHIVOS : "sube"
    DONACIONES ||--o{ DONACION_ARCHIVOS : "adjunta"
    ARCHIVOS ||--o{ DONACION_ARCHIVOS : "pertenece"
    SEROLOGIAS ||--o{ SEROLOGIA_ARCHIVOS : "adjunta"
    ARCHIVOS ||--o{ SEROLOGIA_ARCHIVOS : "pertenece"
    PCI ||--o{ PCI_ARCHIVOS : "adjunta"
    ARCHIVOS ||--o{ PCI_ARCHIVOS : "pertenece"
    TRANSFUSIONES ||--o{ TRANSFUSION_ARCHIVOS : "adjunta"
    ARCHIVOS ||--o{ TRANSFUSION_ARCHIVOS : "pertenece"
    SANGRIAS_TERAPEUTICAS ||--o{ SANGRIA_ARCHIVOS : "adjunta"
    ARCHIVOS ||--o{ SANGRIA_ARCHIVOS : "pertenece"
    ESTUDIOS_INMUNOHEMATOLOGICOS_GESTANTES ||--o{ ESTUDIO_GESTANTE_ARCHIVOS : "adjunta"
    ARCHIVOS ||--o{ ESTUDIO_GESTANTE_ARCHIVOS : "pertenece"
    ESTUDIOS_INMUNOHEMATOLOGICOS_RN ||--o{ ESTUDIO_RN_ARCHIVOS : "adjunta"
    ARCHIVOS ||--o{ ESTUDIO_RN_ARCHIVOS : "pertenece"
```