---
title: SDD (Spec-Driven Development)
tags:
  - software
  - PC
noteOrder: "6"
draft: true
---

# Flujo de Trabajo del Agente / SDD Moderno
```mermaid
flowchart TD
    %% Grupos / Subgráficos
    subgraph Definicion ["Definición y Alcance"]
        N0["0. CONSTITUCIÓN"]
    end

    subgraph Diseno ["Diseño y Planificación"]
	    
        N1["1. ESPECIFICACIÓN<br>(spec.md)"]
        N2["2. CLARIFICACIÓN"]
        N3["3. PLAN TÉCNICO<br>(plan.md)"]
    end

    subgraph Construccion ["Construcción y Control"]
        N4["4. TAREAS (tasks.md)"]
        N5["5. IMPLEMENTACIÓN"]
        N6["6. VALIDACIÓN"]
        Decision{"¿Cambios/<br>mejoras?"}
    end

    NFinal(["PROYECTO<br>COMPLETADO"])

    %% Conexiones y etiquetas
    N0 -- "Una vez por proyecto" --> N1
    N1 -- "El QUÉ y el POR QUÉ" --> N2
    N2 -- "Bucle de preguntas<br>(Mejora la spec)" --> N1
    N2 -- "Decisiones cerradas" --> N3
    N3 -- "El CÓMO: Arquitectura<br>y Datos" --> N4
    N4 -- "Pasos pequeños y<br>verificables" --> N5
    N5 -- "Tarea a tarea (Tests<br>en verde)" --> N6
    N6 -- "Criterios vs Código" --> Decision
    
    %% Retornos y Finalización
    Decision -- "SÍ: Volver a la fuente" --> N1
    Decision -- "NO: Fin del ciclo" --> NFinal
    
    %% Estilos opcionales para asemejarse a la imagen
    style N0 fill:#f5f5f5,stroke:#999,stroke-width:2px, color:#000000
    style N1 fill:#bbdefb,stroke:#1976d2,stroke-width:2px, color:#000000
    style N2 fill:#bbdefb,stroke:#1976d2,stroke-width:2px, color:#000000
    style N3 fill:#ffe0b2,stroke:#f57c00,stroke-width:2px, color:#000000
    style N4 fill:#c8e6c9,stroke:#388e3c,stroke-width:2px, color:#000000
    style N5 fill:#c8e6c9,stroke:#388e3c,stroke-width:2px, color:#000000
    style N6 fill:#c8e6c9,stroke:#388e3c,stroke-width:2px, color:#000000
    style Decision fill:#ffecb3,stroke:#ffa000,stroke-width:2px, color:#000000
    style NFinal fill:#a5d6a7,stroke:#2e7d32,stroke-width:2px, color:#000000
```


| **Fase**                                   | **Pregunta que responde**                              |
| ------------------------------------------ | ------------------------------------------------------ |
| **1. Planificación**                       | ¿Qué problema resolvemos, para quién y merece la pena? |
| **2. Análisis (requisitos)**               | ¿Qué debe hacer exactamente el sistema?                |
| **3. Diseño**                              | ¿Cómo lo vamos a construir?                            |
| **4. Implementación**                      | Construirlo                                            |
| **5. Testing / Integración / QA**          | ¿Hace lo que dijimos que haría?                        |
| **6. Despliegue**                          | Ponerlo en manos de usuarios                           |
| **7. Mantenimiento / Mejora / Corrección** | Que siga funcionando y evolucione                      |


# Notación EARS (Easy Approach to Requirements Syntax)

|**Tipo**|**Plantilla**|**Lógica**|**Ejemplo**|
|---|---|---|---|
|**«Ubiquo» (Ubiquitous)**|`EL SISTEMA [comportamiento]`|Siempre activo|EL SISTEMA almacenará todos los datos en un archivo JSON local|
|**«Dirigido por evento» (EventDriven)**|`CUANDO [evento], EL SISTEMA [respuesta]`|Disparado por un estímulo externo|CUANDO el usuario ejecute habits done, EL SISTEMA registrará la fecha|
|**«Dirigido por estado» (StateDriven)**|`MIENTRAS [estado], EL SISTEMA [respuesta]`|Activo durante un estado específico|MIENTRAS no existan hábitos, EL SISTEMA mostrará una invitación|
|**«Comport. no deseado» (Unwanted)**|`SI [condición no deseada], ENTONCES EL SISTEMA [respuesta]`|Manejo de errores y casos límite|SI el hábito ya fue completado hoy, ENTONCES EL SISTEMA lo comunicará sin duplicar|
|**«Funcionalidad opcional» (Optional)**|`DONDE [opción activa], EL SISTEMA [respuesta]`|Funciones específicas de alcance|DONDE se pase la opción --verbose, EL SISTEMA mostrará info de depuración|

# Prompts SSD

### 1. Setup, constitución y AGENTS.md

**Constitución:**
```
Vamos a crear la constitución de un proyecto nuevo: una CLI en Python para
registrar hábitos de estudio y calcular rachas. Es un proyecto educativo que
debe poder mantener un desarrollador junior.

Proponme un docs/constitution.md con 6 principios innegociables, cortos y
verificables, que cubran: simplicidad del stack, relación entre spec y código,
separación entre lógica e interfaz, política de tests, persistencia de datos
e idioma del código y los mensajes. Máximo 15 líneas. Espera mi aprobación.
```

Genera el /docs/constitution.md

Escribimos el AGENTS.md

**Especificación:**
```
NO escribas código en ningún momento. Vamos a redactar la especificación de la
primera funcionalidad de habits-cli. Lee docs/constitution.md.

Idea inicial: una CLI con tres comandos: crear un hábito, marcarlo como hecho
hoy, y listar los hábitos con su racha de días consecutivos.

Tu trabajo:
1. Hazme preguntas de UNA en UNA para eliminar ambigüedades (casos límite,
   comportamiento con errores, qué queda fuera del MVP). Máximo 6 preguntas.
2. Con mis respuestas, genera specs/001-habits-mvp/spec.md con esta estructura:
   contexto y objetivo, usuarios, historias de usuario, requisitos funcionales
   numerados (RF-x) con criterios de aceptación en notación EARS en español,
   requisitos no funcionales, casos límite, fuera de alcance, criterios de
   finalización y dudas abiertas marcadas como [NECESITA ACLARACIÓN].
3. El QUÉ y el POR QUÉ. Nada de stack, arquitectura ni nombres de archivos:
   eso irá en el plan.
```

Genera el specs/001-habits-mvp/spec.md

**Clarificación:**

```
Revisa specs/001-habits-mvp/spec.md como si fueras un QA muy profesional.
Lista: (1) ambigüedades restantes, (2) contradicciones entre requisitos,
(3) casos límite no cubiertos, (4) conflictos con docs/constitution.md.
No propongas soluciones todavía: solo detecta. Formato: lista numerada.
```

**Planificación:**

```
Lee docs/constitution.md y specs/001-habits-mvp/spec.md. NO escribas código.
Genera specs/001-habits-mvp/plan.md con: estructura de módulos, modelo de
datos JSON con un ejemplo, algoritmo de cálculo de racha en pseudocódigo,
contrato de la CLI (comandos, salidas, códigos de salida), decisiones técnicas
justificadas (y su alternativa descartada), y estrategia de tests. Todo debe
respetar la constitución y cubrir todos los RF. Marca qué RF cubre cada parte.
```

Genera el specs/001-habits-mvp/plan.md

**Tareas:**

```
A partir de spec.md y plan.md, genera specs/001-habits-mvp/tasks.md:
tareas pequeñas (máx. 20-30 min cada una), en orden de dependencia, cada una
con los RF que cubre y una línea "Hecho cuando:" verificable. Usa checkboxes.
```

_Genera el [specs/001-habits-mvp/tasks.md](https://github.com/mouredev/hello-sdd/blob/main/habits-cli/specs/001-habits-mvp/tasks.md)_

**Implementación:**

```
Implementa SOLO la tarea T2 de specs/001-habits-mvp/tasks.md, siguiendo
plan.md y la constitución. Escribe primero los tests, luego el código.
Ejecuta pytest -q y muéstrame el resultado. Al terminar: marca T2 en tasks.md,
indica qué RF cubre y PÁRATE. No empieces T3.
```

_Genera la implementación del código dentro de /habits_

**Validación**

```
Recorre specs/001-habits-mvp/spec.md requisito por requisito (RF-1 a RF-11).
Para cada uno indica: qué test lo cubre, y el resultado de ejecutarlo.
Si algún RF no está cubierto o falla, dilo claramente. Después comprueba los
criterios de finalización y dame un veredicto: ¿la spec está cumplida?
```

**Próximos pasos**

```
Nuevo requisito para habits-cli: marcar como hecho el día de ayer con
`habits done <nombre> --ayer`. NO toques código. Primero: actualiza
specs/001-habits-mvp/spec.md (nuevo RF con EARS + casos límite: ¿y si ayer
ya estaba marcado? ¿afecta a la racha?) y muéstrame el diff de la spec.
```