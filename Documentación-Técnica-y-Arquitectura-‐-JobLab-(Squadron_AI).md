# Documentación Técnica y Arquitectura - JobLab (Squadron_AI)

Esta Wiki recopila las principales decisiones de diseño, la estructura arquitectónica, los patrones de software implementados y la visión de escalabilidad correspondientes a la **Entrega No. 1** del proyecto.

---

## 1. Justificación de la Estructura de Carpetas

La arquitectura de **JobLab (Squadron_AI)** fue diseñada siguiendo principios de **Domain-Driven Design (DDD)** y **Clean Architecture**, con el objetivo de mantener una separación clara de responsabilidades, reducir el acoplamiento entre componentes y facilitar la mantenibilidad, evolución y escalabilidad del sistema.

La organización de los componentes se estructura de la siguiente manera:

- `organization/domain/`: Contiene los elementos relacionados con el dominio del negocio, incluyendo lógica de negocio, validaciones, esquemas y patrones creacionales como `builders.py`. Esta capa busca mantenerse independiente de frameworks web, bases de datos y proveedores externos.

- `organization/services.py`: Representa la capa de aplicación (*Service Layer*). Su responsabilidad es orquestar los casos de uso del sistema, coordinando las operaciones entre el dominio, los proveedores externos y la persistencia, evitando concentrar lógica de negocio en las vistas.

- `organization/infra/`: Contiene los adaptadores y componentes relacionados con infraestructura externa. Destaca `factory.py`, utilizado para desacoplar la creación y selección de proveedores de Inteligencia Artificial mediante el patrón **Factory**.

- `organization/views.py`: Contiene las vistas web tradicionales y se encarga principalmente del manejo de las solicitudes y respuestas HTTP correspondientes a la interfaz web.

- `organization/api_views.py`: Contiene los endpoints REST implementados mediante **Django REST Framework (DRF)**. Esta capa se mantiene enfocada en la recepción, validación y transformación de solicitudes y respuestas, delegando la ejecución de los casos de uso a la capa de servicios.

Esta separación permite que los cambios en la infraestructura tecnológica, en los proveedores de IA o en los mecanismos de persistencia tengan un impacto limitado sobre las reglas centrales del negocio.

---

## 2. Diagrama de Secuencia del Flujo Crítico

El siguiente diagrama representa el flujo principal para la generación automática de una propuesta organizacional a partir de la descripción proporcionada por el propietario de una empresa.

```mermaid
sequenceDiagram
    autonumber

    actor Owner as Dueño de la empresa
    participant View as GenerateOrganizationView / APIView
    participant Bootstrap as Composition Root
    participant Factory as AIProviderFactory
    participant Service as GenerateOrganizationService
    participant AI as OrganizationGenerator
    participant Parser as ResponseParser / Pydantic
    participant Builder as VacancyBuilder
    participant DB as SQLite / PostgreSQL

    Owner->>View: Descripción de la empresa
    View->>Bootstrap: build_generation_service()
    Bootstrap->>Factory: create(AI_PROVIDER)
    Factory-->>Bootstrap: Mock o proveedor Google Gemini
    Bootstrap-->>View: Servicio con proveedor inyectado

    View->>Service: execute(descripción)
    Service->>AI: generate(descripción)
    AI-->>Parser: JSON estructurado
    Parser-->>Service: OrganizationProposal válida

    Service->>DB: Crear plan y departamentos (atomic)

    loop Por cada vacante
        Service->>Builder: Configuración mediante Fluent Interface
        Builder-->>Service: Vacancy válida sin persistir
        Service->>DB: vacancy.save()
    end

    Service-->>View: OrganizationalPlan
    View-->>Owner: Organigrama y vacantes generadas
```

### Descripción del flujo

1. El propietario de la empresa proporciona una descripción de su organización mediante la interfaz de la aplicación.
2. La vista delega la construcción del servicio de generación al **Composition Root**, responsable de configurar las dependencias de la aplicación.
3. `AIProviderFactory` determina qué proveedor de Inteligencia Artificial debe utilizarse según la configuración del entorno.
4. `GenerateOrganizationService` ejecuta el caso de uso de generación.
5. `OrganizationGenerator` solicita al proveedor de IA una propuesta organizacional estructurada.
6. `ResponseParser` valida y transforma la respuesta utilizando estructuras definidas mediante Pydantic.
7. El servicio crea el plan organizacional y sus departamentos dentro de una operación transaccional.
8. Para cada vacante, `VacancyBuilder` construye una entidad válida utilizando una interfaz fluida.
9. Las vacantes son persistidas en la base de datos.
10. Finalmente, el servicio devuelve el `OrganizationalPlan` a la capa de presentación, que lo transforma en la respuesta correspondiente para el usuario.

---

## 3. Implementación de Patrones Creacionales

### Builder Pattern

**Ubicación:** `organization/domain/builders.py`

El patrón **Builder** se utiliza para construir entidades complejas como las vacantes (`Vacancy`) de forma controlada, legible y reutilizable.

La implementación utiliza una **Fluent Interface**, permitiendo encadenar diferentes configuraciones antes de ejecutar `build()`.

Conceptualmente:

```text
VacancyBuilder
    │
    ├── set_title(...)
    ├── set_department(...)
    ├── set_requirements(...)
    ├── set_responsibilities(...)
    │
    └── build()
          │
          ▼
      Vacancy válida
```

Este patrón permite centralizar la construcción y validación de objetos complejos antes de su persistencia, reduciendo la posibilidad de crear entidades en estados inconsistentes.

### Factory Pattern

**Ubicación:** `organization/infra/ai/factory.py`

El patrón **Factory** se utiliza para desacoplar la creación de los proveedores de Inteligencia Artificial de la lógica de aplicación.

La fábrica permite seleccionar el proveedor de acuerdo con la configuración del entorno, por ejemplo:

```text
AIProviderFactory
        │
        ├── MOCK
        │
        └── GOOGLE GEMINI
```

Esto permite utilizar un proveedor `MOCK` durante pruebas y desarrollo, mientras que en entornos de ejecución reales se puede utilizar un proveedor como **Google Gemini**, sin modificar la lógica principal de `GenerateOrganizationService`.

La utilización de este patrón facilita la incorporación futura de nuevos proveedores y reduce el acoplamiento entre la aplicación y una implementación específica de infraestructura.

---

## 4. Visión de Escalabilidad: Integración con un API Gateway

La arquitectura de **JobLab** está preparada para incorporar un **API Gateway** en futuras fases de crecimiento y escalabilidad horizontal.

Una posible arquitectura futura sería:

```text
                         ┌─────────────────┐
                         │    Front-End    │
                         └────────┬────────┘
                                  │
                                  ▼
                         ┌─────────────────┐
                         │   API Gateway   │
                         │                 │
                         │ Authentication  │
                         │ Rate Limiting   │
                         │ Routing         │
                         └────────┬────────┘
                                  │
                    ┌─────────────┼─────────────┐
                    ▼             ▼             ▼
             ┌────────────┐ ┌────────────┐ ┌────────────┐
             │ Agent API  │ │ Mission API│ │ Future API │
             │ Instance 1 │ │ Instance 2 │ │ Service N  │
             └────────────┘ └────────────┘ └────────────┘
```

### 4.1 Desacoplamiento de rutas y versionamiento

Los endpoints REST se organizan mediante rutas versionadas, por ejemplo:

```text
/api/v1/
```

Este enfoque permite mantener contratos estables con los consumidores de la API y facilita que un API Gateway pueda enrutar las solicitudes hacia diferentes instancias o servicios en futuras etapas.

De esta forma, el sistema puede evolucionar progresivamente desde un **monolito modular** hacia una arquitectura distribuida sin requerir una reestructuración inmediata del dominio.

### 4.2 Autenticación y seguridad

El API Gateway puede asumir determinadas responsabilidades relacionadas con la seguridad, como:

- Validación de JWT.
- Gestión de API Keys.
- Control de acceso inicial.
- Terminación TLS.
- Identificación del cliente.
- Aplicación de políticas de seguridad.

Esto permite realizar un proceso de **security offloading**, reduciendo responsabilidades repetitivas en los servicios internos.

Sin embargo, las reglas críticas de autorización y las validaciones relacionadas con el negocio deben permanecer también protegidas dentro del backend, evitando depender exclusivamente del Gateway para garantizar la seguridad de la aplicación.

### 4.3 Rate Limiting y Throttling

Las operaciones basadas en Inteligencia Artificial pueden generar un consumo significativo de recursos debido al uso de modelos de lenguaje y tokens.

Por este motivo, el API Gateway puede funcionar como una primera línea de defensa mediante políticas de:

- Rate limiting.
- Cuotas por cliente.
- Límites de solicitudes.
- Control de tráfico.
- Filtrado inicial de peticiones.

De esta manera, las solicitudes que excedan los límites establecidos pueden ser rechazadas antes de llegar al backend y consumir recursos de inferencia.

Estas medidas pueden complementarse con políticas internas de negocio encargadas de controlar límites específicos de cada organización o usuario.

---

## 5. Beneficios Arquitectónicos

La arquitectura implementada proporciona los siguientes beneficios:

| Principio / Patrón | Beneficio |
|---|---|
| **DDD** | Permite organizar el código alrededor de conceptos y reglas propias del dominio. |
| **Clean Architecture** | Reduce el acoplamiento entre la lógica de negocio y los detalles tecnológicos. |
| **Service Layer** | Centraliza y orquesta los casos de uso de la aplicación. |
| **Builder Pattern** | Facilita la construcción controlada de entidades complejas. |
| **Factory Pattern** | Permite intercambiar proveedores de IA sin modificar la lógica de aplicación. |
| **Pydantic / Validation** | Permite validar respuestas estructuradas provenientes de servicios externos. |
| **Atomic Transactions** | Mantiene la consistencia de las operaciones de persistencia. |
| **API Versioning** | Facilita la evolución y compatibilidad de los contratos de la API. |
| **API Gateway** | Permite centralizar routing, seguridad y control de tráfico. |
| **Escalabilidad horizontal** | Permite incorporar múltiples instancias del backend según la demanda. |

---

## 6. Conclusión

La arquitectura de **JobLab (Squadron_AI)** establece una base orientada a la mantenibilidad, extensibilidad y escalabilidad del sistema.

La separación entre las capas de **dominio, aplicación, infraestructura y presentación** permite mantener las reglas principales del negocio desacopladas de frameworks, bases de datos y proveedores externos.

La implementación de los patrones **Builder** y **Factory** permite gestionar de manera estructurada la creación de entidades complejas y la integración con diferentes proveedores de Inteligencia Artificial.

Finalmente, el uso de **API versioning** y la posibilidad de incorporar un **API Gateway** proporcionan una ruta de evolución hacia escenarios de mayor tráfico y despliegues distribuidos, manteniendo la arquitectura preparada para futuras necesidades de escalabilidad.

En conjunto, estas decisiones buscan proporcionar una arquitectura sólida para la evolución de JobLab como plataforma basada en Inteligencia Artificial.