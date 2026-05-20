Arquitectura
```mermaid
flowchart LR
    U[Usuario] --> F[Frontend\nHTML + JavaScript + Leaflet]
    F --> B[Backend\nFastAPI]
    B --> A[Autenticacion\nlogin, registro, sesion]
    B --> C[Cache JSON]
    B --> P[Pipeline MCDA]

    P --> D[Datos de entrada\nGeoJSON, CSV, SQLite]
    P --> H[Generacion de grilla H3]
    P --> FE[Ingenieria de caracteristicas]
    P --> N[Normalizacion]
    P --> M[Modelos MCDA\nAHP, WLC, BWM + PROMETHEE]
    P --> R[Ranking de zonas]
    P --> O[Salidas\nCSV, GeoJSON, HTML, reporte]

    B --> L[LODs para mapa]
    L --> F
```
Flujo Del Pipeline
```mermaid
flowchart TD
    I[Inicio] --> B1[Cargar frontera de Colombia]
    B1 --> B2[Generar grilla hexagonal H3]
    B2 --> B3[Construir features espaciales]
    B3 --> B4[Validar dataframe]
    B4 --> B5[Normalizar criterios a escala 0 a 1]

    B5 --> D{Algoritmo seleccionado}
    D --> W[WLC\nPesos con Random Forest]
    D --> A[AHP\nPesos con matriz de comparacion]
    D --> P[BWM + PROMETHEE II\nPesos y ranking multicriterio]

    W --> S[Calcular suitability score]
    A --> S
    P --> S

    S --> R[Rankear ubicaciones]
    R --> X[Aplicar filtro por area protegida]
    X --> V[Generar visualizaciones]
    V --> E[Exportar CSV, GeoJSON, mapa HTML y reporte]
    E --> F[Fin]
```
Secuencia De Uso
```mermaid
sequenceDiagram
    actor U as Usuario
    participant F as Frontend
    participant B as Backend FastAPI
    participant C as Cache
    participant P as Pipeline MCDA

    U->>F: Inicia sesion
    F->>B: POST /auth/login
    B-->>F: Cookie de sesion

    U->>F: Selecciona modelo
    F->>B: GET /models
    B-->>F: Modelos disponibles

    U->>F: Ejecuta modelo
    F->>B: POST /run-model

    B->>C: Buscar resultado en cache
    alt Cache disponible
        C-->>B: Resultado guardado
    else No existe cache
        B->>P: Ejecutar pipeline
        P-->>B: Scores, ranking y LODs
        B->>C: Guardar resultado
    end

    B-->>F: Respuesta con lod0, lod1, lod3
    F-->>U: Renderizar mapa e informacion del hexagono
```


