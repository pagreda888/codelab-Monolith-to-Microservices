## Reflexiones — Migración de Monolito a Microservicios

### 1. ¿Por qué migrar `Orders` y `Products` antes que el Frontend?

Porque es donde reside la **lógica de negocio**, los servicios de `Orders` y `Products` cambian con más frecuencia y son los que más se benefician de estar independientes para escalar y desplegarse por su cuenta. 

Extraerlos primero permitió:
* **Validar la integración sin arriesgar la experiencia del usuario:** El monolito siguió sirviendo la interfaz (UI) mientras se redirigía un *endpoint* a la vez. 
* **Mantener el Frontend como el "último bloque":** Como la interfaz consume `/api/orders` y `/api/products`, extraerla al final fue tan directo como apuntar sus variables de entorno a las nuevas URLs de los microservicios.

> **En resumen:** Aplicamos el patrón **Strangler Fig** (Higuera Estranguladora). El monolito actuó como *host* mientras sus capacidades se extraían de forma incremental. Hacerlo al revés no habría tenido sentido: habríamos terminado con un Frontend "independiente" que aún dependía de un monolito acoplado internamente.

---

### 2. Restricciones del monolito: ¿Qué necesitaba el código para sobrevivir a la descomposición?

Para poder descomponer el monolito de forma limpia, el código original ya debía cumplir con ciertos principios de diseño:

* **Separación clara por dominio:** Los *endpoints* de `/orders` y `/products` estaban bien delimitados. Esto permitió "desprenderlos" como servicios independientes sin arrastrar dependencias del resto del sistema.
* **Configuración mediante variables de entorno (`.env.monolith`):** El monolito reservaba rutas internas que luego pudieron reemplazarse por URLs completas (ej. `http://localhost:8081/api/orders`) cambiando la configuración, sin necesidad de tocar la lógica de negocio.

Si el monolito hubiera compartido funciones globales o una base de datos acoplada de forma transversal, probar y extraer el servicio de `Orders` de forma independiente habría sido imposible sin un *refactor* masivo previo.

---

### 3. Trade-offs: ¿Qué se volvió más difícil y qué más fácil?

#### Lo que se volvió más difícil: **La Operación**
* **Observabilidad y trazabilidad:** Al pasar de 1 a 3 procesos independientes, rastrear una petición de principio a fin es más complejo. Si algo falla, hay que investigar en cuál servicio ocurrió (requiere *logs* centralizados, métricas y *tracing*).
* **Gestión de infraestructura:** Hay más objetos de red, puertos y configuraciones individuales que administrar.

#### Lo que se volvió más fácil: **El Desarrollo y Despliegue**
* **Despliegues y escalado independientes:** Cada microservicio se puede versionar, lanzar y escalar según su propia demanda (por ejemplo, escalar solo `Orders` en temporada alta).
* **Resiliencia:** En el laboratorio se evidenció al actualizar el monolito: se regeneró su imagen sin afectar a los otros servicios. Además, si un *Pod* caía, los *Deployments* de Kubernetes lo levantaban automáticamente.

---

### 4. Entorno de práctica (Lab) vs. CI/CD en Producción

| Aspecto | Laboratorio Manual | CI/CD en Producción |
| :--- | :--- | :--- |
| **Gestión de Configuración** | Editar `.env.monolith` manualmente, recompilar el bundle y reconstruir la imagen Docker (`kubectl set image`). | Se usan **ConfigMaps** o **Secrets** inyectados en tiempo de ejecución. Cambiar una URL es solo un `kubectl apply` del ConfigMap, **sin recompilar la imagen**. |
| **Flujo de Despliegue** | Pasos ejecutados a mano por el desarrollador (propenso a olvidar la recompilación de *assets*). | Pipelines automáticos (GitHub Actions, ArgoCD). Detectan el *commit*, ejecutan *tests*, compilan, etiquetan y despliegan vía *rolling-update* con opción de *rollback*. |
| **Validación** | Verificación manual al finalizar el laboratorio. | Pruebas automatizadas, *policy-as-code* y paso controlado por ambientes (*dev* → *staging* → *prod*). |

> **Conclusión:** El laboratorio reproduce de forma explícita y humana la misma secuencia de pasos que un pipeline de CI/CD ejecuta de manera automática, auditable y reproducible en producción.