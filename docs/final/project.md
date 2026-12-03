# AIComp · Documentación del proyecto

**La IA de tu empresa, montada a medida y sin salir de tu oficina.**

Equipo DAMN: Daniel Ríos Zea, Álvaro Morón López, Manuel Jesús Jiménez Romero y José Ramón Neira Vega · Proyecto Intermodular 2º DAW · ILERNA Sevilla · 19 de noviembre de 2026

Documento único del proyecto. Reúne en un solo hilo todo lo trabajado en la fase de planificación, sin dividirlo por sprints. La versión completa de cada parte está en los [anexos](#anexos).

| # | Parte |
| --- | --- |
| 1 | [La necesidad](#1-la-necesidad) |
| 2 | [La solución](#2-la-solución) |
| 3 | [Qué nos diferencia](#3-qué-nos-diferencia) |
| 4 | [La plataforma web](#4-la-plataforma-web) |
| 5 | [Diseño: arquitectura, flujos y wireframes](#5-diseño-arquitectura-flujos-y-wireframes) |
| 6 | [Criterios de calidad](#6-criterios-de-calidad) |
| 7 | [Recursos humanos](#7-recursos-humanos) |
| 8 | [Recursos materiales](#8-recursos-materiales) |
| 9 | [Presupuesto](#9-presupuesto) |
| 10 | [Viabilidad](#10-viabilidad) |
| 11 | [Cómo trabajamos](#11-cómo-trabajamos) |
| 12 | [Retrospectiva](#12-retrospectiva) |

---

## 1. La necesidad

**Las pymes quieren usar IA con sus propios documentos, pero no pueden sacar esos datos de la empresa ni tienen a nadie que sepa montarla en casa.**

- **IA en la nube:** los documentos salen de la empresa. Choca con el secreto profesional, el RGPD y la confianza de sus clientes.
- **IA en local:** hay que elegir el hardware, instalar los modelos y conectarlos a los documentos. Las tiendas venden solo piezas, y los integradores son pocos y locales.

| Quién lo sufre | Qué necesita |
| --- | --- |
| **Cliente:** gerentes de autónomos y pymes de 1 a 100 empleados (despachos, gestorías, clínicas, ingenierías) | Una solución con precio cerrado, sin contratar ingenieros de IA |
| **Usuario final:** los empleados que redactan, resumen y buscan información | Un asistente fácil que conozca los documentos de su empresa |
| **Otros afectados:** los clientes de la pyme y los reguladores | Que los datos no salgan de la oficina y que se cumpla la ley |

**Por qué ahora:** el 21,1 % de las empresas con 10 o más empleados ya usa IA, 8,7 puntos más que un año antes (Instituto Nacional de Estadística, 2025, como se citó en Europa Press, 2025). El 91 % de los responsables de TI quiere sus datos en infraestructura propia, privada o híbrida (Cloudian, 2026), y PcComponentes entró en este mercado en octubre de 2026 (Andrés, 2026).

## 2. La solución

**AIComp** vende equipos para ejecutar IA dentro de la propia empresa: cada equipo es un servidor de IA para la oficina, una sola máquina que usa toda la plantilla. Llegan con modelos abiertos ya instalados (Qwen, Gemma o Mistral, con licencias de uso comercial; Wevelsiep, 2026) y conectados a los documentos del cliente, con instalación, personalización y mantenimiento.

**Lo que construimos nosotros es la plataforma web de AIComp:** una tienda online con un **configurador que recomienda el equipo según el número de usuarios y el uso** (no según las piezas) y un **área de cliente** para seguir pedidos y servicios.

| ✅ Ventajas | ⚠️ Inconvenientes |
| --- | --- |
| Los datos no salen de la oficina | Hardware caro y volátil: la RTX PRO 6000 pasó de 7.628 € a 17.003 € en 12 meses (GPU PRIX, s. f.) |
| Sin cuota por usuario: para 50 usuarios, un equipo de 5.000–8.000 € frente a 10.800 $ al año de Copilot Business (eesel AI, 2026) | Un competidor grande, PcComponentes, ya vende IA local a empresas (Andrés, 2026) |
| Lista para usar: el cliente no necesita ingenieros de IA | No sustituye a la nube en todo: no se integra con Office como Copilot |
| Ingresos recurrentes por los servicios | Los servicios escalan peor que la tienda: dependen de personas |

Descartamos la **nube privada** (el cliente seguiría pagando cada mes y dependiendo de un tercero) y el **renting de equipos** (con precios de GPU tan volátiles, el riesgo del hardware recaería en AIComp).

## 3. Qué nos diferencia

Los modelos locales son la base de AIComp, no lo que la diferencia: todos los competidores analizados ya venden IA local. Lo que nos diferencia es **la combinación de cuatro cosas que hoy nadie une**:

| Diferencial | Qué hace AIComp | Qué hay hoy |
| --- | --- | --- |
| **1. Por sector** | Paquetes para despachos, gestorías y clínicas: modelo, plantillas, cumplimiento y formación de cada profesión | Se vende por hardware, formato o tamaño |
| **2. Un resultado, no un equipo** | El cliente elige «asistente para mi gestoría de 5 personas» y lo recibe con sus documentos ya cargados | Las tiendas venden la máquina |
| **3. La IA no se queda vieja** | Cuota mensual publicada: actualizar modelos, reindexar documentos y soporte remoto en toda España | Mantenimiento a medida y presencial solo en su zona (AIHARD, s. f.) |
| **4. Recomendación independiente** | Ganamos con los servicios, no con el hardware: recomendamos el equipo más barato que cumple | Una tienda gana más cuanto más caro vende |

Es una innovación de proceso, de modelo de negocio y de experiencia de usuario, no tecnológica. La especialización por sector exige conocer la normativa y el día a día de cada profesión: es lo más difícil de copiar para una tienda generalista.

## 4. La plataforma web

### 4.1 Módulos

| Estado | Módulos |
| --- | --- |
| **MVP** (8) | Páginas públicas por sector · Catálogo de equipos · **Configurador por uso** · Cuentas y acceso · Carrito, presupuesto y pedido · Servicios y cuota de mantenimiento · Área de cliente · Panel de administración |
| **Simulados** (3) | Pago (presupuesto y transferencia que el administrador marca como pagada) · Avisos por correo (Mailpit) · Logística y plazos (plazo de entrega en lugar de stock) |
| **Después del MVP** (4) | Demostración con documentos de ejemplo · Correo real · Varios idiomas · App móvil |

### 4.2 Roles de usuario

| Rol | Qué puede hacer |
| --- | --- |
| **Visitante** | Ver las páginas y el catálogo, usar el configurador y ver su presupuesto. Registrarse |
| **Cliente (empresa)** | Guardar presupuestos, confirmar pedidos, contratar la puesta en marcha y el mantenimiento, y seguir sus pedidos. Un usuario por empresa en el MVP |
| **Administrador (AIComp)** | Mantener el catálogo, las reglas del configurador y los servicios; marcar los pedidos como pagados y mover su estado |

### 4.3 El configurador

Pregunta dos datos: **número de usuarios y uso**. La API aplica reglas fijas sobre el catálogo, sin IA, y devuelve **el equipo más económico que cumple**, con una explicación de por qué se ha elegido, más la puesta en marcha y la cuota mensual de mantenimiento. El administrador ajusta el catálogo y las reglas sin tocar código.

> **Decisión de diciembre de 2026:** el configurador deja de preguntar el sector. El equipo lo deciden los usuarios (el tamaño) y el uso (el tipo de modelo); el sector no cambia la máquina. La adaptación a cada profesión (modelo, asistentes preparados y cumplimiento) la hace el técnico en la puesta en marcha. Las páginas por sector se mantienen como puerta de entrada y pueden abrir el configurador con un uso sugerido.

**Camino del cliente:** página de sector → configurador → presupuesto → carrito → pedido → área de cliente.

## 5. Diseño: arquitectura, flujos y wireframes

### 5.1 Arquitectura

```mermaid
flowchart LR
    U["Navegador del usuario<br/>visitante, cliente o administrador"]

    subgraph CF["Cloudflare Pages"]
        FE["Frontend<br/>React + Tailwind CSS"]
    end

    subgraph LC["Laravel Cloud"]
        API["API REST Laravel<br/>reglas del configurador y precios<br/>presupuestos y pedidos<br/>acceso y permisos por rol"]
        PAY["Pago simulado<br/>el administrador marca<br/>el pedido como pagado"]
    end

    subgraph SB["Supabase"]
        DB[("PostgreSQL<br/>solo como base de datos")]
    end

    subgraph DEV["Solo en desarrollo"]
        MP["Mailpit"]
    end

    U -->|HTTPS| FE
    FE -->|"HTTPS / JSON"| API
    API -->|consultas SQL| DB
    API -->|"correos de registro y de pedido"| MP
```

El frontend solo pinta las pantallas: todo lo decide la API (reglas, precios, pedidos y permisos), así que el resultado no se puede manipular desde el navegador. Supabase se usa solo como base de datos y el acceso lo gestiona Laravel. El camino del cliente y el funcionamiento del configurador tienen su propio diagrama en el [anexo de arquitectura y flujos](../sprint-3/01-architecture.md).

### 5.2 Wireframes

Cinco pantallas clave en baja fidelidad, hechas en [Figma](https://www.figma.com/design/oAk9bo7HjgHIskcGZ9DAah): página de sector, configurador, resultado y presupuesto, área de cliente y panel de pedidos ([anexo de wireframes](../sprint-3/02-wireframes.md)).

![Configurador](../sprint-3/wireframes/02-configurator.png)

*Este wireframe es del Sprint 3 y aún muestra la pregunta de sector, que se eliminó en diciembre de 2026 (apartado 4.3).*

![Resultado y presupuesto](img/quote.png)

## 6. Criterios de calidad

Los 11 módulos del MVP se agrupan en **ocho Epics por dominio**, cada una con su Definition of Done e indicadores medibles: un número, un sí/no o una prueba. Cada Epic incluye su propia parte del panel de administración, así que se puede enseñar entera al terminarla. Esta organización sustituye a la de cinco Epics del Sprint 3 ([anexo de calidad](../sprint-3/03-quality.md)), que se revisó en diciembre de 2026 porque varias Epics juntaban trabajos muy distintos y la de administración dependía de todas las demás.

| Epic | Qué incluye | Ejemplo de indicador |
| --- | --- | --- |
| **E0 Base técnica** | Estructura del repo, entorno local, *seeders*, despliegue, correo de desarrollo y diseño común | Cualquiera del equipo lo arranca en local con el README, y cada fusión en `main` se despliega: sí/no |
| **E1 Cuentas y acceso** | Registro de empresa, inicio y cierre de sesión, recuperar contraseña, los 3 roles y sus permisos | Cada rol recibe 403 fuera de lo suyo en el 100 % de las pruebas |
| **E2 Contenido público** | Portada, páginas por sector, "cómo funciona", contacto y páginas legales | Cada sector tiene su página, y las legales están enlazadas en todas |
| **E3 Catálogo** | Listado y ficha con plazo de entrega; alta, edición y baja desde el panel | Un equipo dado de alta en el panel aparece en la tienda sin tocar código: sí/no |
| **E4 Configurador** | Cuestionario, reglas en la API, recomendación explicada y edición de reglas desde el panel | El 100 % de las combinaciones devuelve un equipo, y siempre el más económico que cumple |
| **E5 Presupuesto y carrito** | Guardar el presupuesto, pasarlo al carrito, puesta en marcha y cuota | Los importes del presupuesto llegan al carrito sin variación |
| **E6 Pedido, pago y avisos** | Confirmar el pedido, pago simulado, correos, estados y logística desde el panel | Sin sesión se crean 0 pedidos, y cada cambio de estado queda registrado |
| **E7 Área de cliente** | Presupuestos, pedidos con su estado y servicios contratados | Pedir un pedido ajeno devuelve 403 en el 100 % de los intentos |

Toda Epic cumple además una Definition of Done general: desplegada, sin errores en el flujo principal, usable desde 360 px, permisos probados con los tres roles, Lighthouse de 90 o más en rendimiento y accesibilidad (Chrome for Developers, 2019), reproducible en local y documentada.

## 7. Recursos humanos

Los cuatro miembros del equipo somos los **socios** que dirigen AIComp y **no cobramos**. El trabajo lo hacen personas contratadas; la gestoría y la asesoría son externas:

| Para… | Puesto | Tipo | Sueldo bruto de referencia |
| --- | --- | --- | --- |
| **Construir la web** (enero a mayo de 2027) | Desarrollador/a frontend y desarrollador/a backend | Contratados, temporales | 24.000 € al año (JobRise Team, 2026) |
| **Operar AIComp** (desde junio de 2027) | Técnico/a de sistemas e IA | Contratado | 23.000 € al año (Navalon Pascual, 2026) |
| | Segundo técnico/a de sistemas e IA, desde 2029 | Contratado | 23.000 € al año (Navalon Pascual, 2026) |
| | Desarrollador/a web de mantenimiento | Contratado, media jornada | 12.000 € al año |
| | Gestoría, asesoría legal, protección de datos y prevención de riesgos | Externos | Cuotas mensuales y anuales |

No hay comercial: vende la web, con marketing digital, y el técnico hace las demostraciones.

**Dirección:** Dani, Product Owner; Sergio Montes, Scrum Master y asesor; Álvaro, Manuel Jesús y Neira, equipo de desarrollo.

## 8. Recursos materiales

| Pieza | Decisión |
| --- | --- |
| Frontend | React y Tailwind CSS en Cloudflare Pages (plan gratuito) |
| API | Laravel en Laravel Cloud, plan Starter (5 $ al mes; Laravel, s. f.) |
| Base de datos | PostgreSQL en Supabase: gratuito durante el desarrollo y plan Pro en producción (Supabase, s. f.) |
| Entorno local | XAMPP con `pdo_pgsql` y PostgreSQL local |
| Dominio | `aicomp.es` |
| Pagos y correo | Simulados: transferencia marcada a mano y Mailpit |
| Herramientas | VS Code, Git, GitHub con su tablero y Figma |
| Local | Nave de 150 m² en Sevilla con oficina y taller de montaje, desde mayo de 2027 |
| Equipos | Portátiles y monitores del personal, un NVIDIA DGX Spark para demostraciones y un NAS para copias |

## 9. Presupuesto

Los tres primeros años de AIComp, de 2027 a 2029, sin IVA y antes de impuestos. En el año 1 se construye la web (enero a mayo) y se vende de junio a diciembre. Los supuestos, el detalle de gastos y las fuentes están en la **[hoja de cálculo del presupuesto](../budget/aicomp-budget.xlsx)**.

| | Año 1 (2027) | Año 2 (2028) | Año 3 (2029) |
| --- | ---: | ---: | ---: |
| Clientes nuevos | 15 | 32 | 45 |
| Ingresos (equipo, puesta en marcha y mantenimiento) | 147.750 € | 341.200 € | 510.900 € |
| Compra de los equipos vendidos | −108.000 € | −230.400 € | −324.000 € |
| Gastos e inversión, con un 10 % de contingencias | −99.680 € | −76.321 € | −111.518 € |
| **Resultado** | **−59.930 €** | **+34.479 €** | **+75.382 €** |
| Acumulado | −59.930 € | −25.451 € | +49.931 € |

El primer año se pierde dinero porque se construye la web y solo se vende siete meses. Desde el segundo hay beneficio, y en el tercero se recupera todo lo invertido. El personal es el mayor gasto. Los equipos se compran bajo pedido en cada venta, por eso van en su propia fila.

## 10. Viabilidad

| Ámbito | Riesgo principal | Respuesta |
| --- | --- | --- |
| **Técnico** | Instalar y mantener modelos exige ingeniería de IA; la web, aprender React y Laravel | Procesos por sector y un técnico de IA contratado; web con alcance acotado |
| **Económico** | Margen del hardware bajo y volátil; unos 60.000 € que financiar por la pérdida del primer año | Montaje bajo pedido, sin stock; el margen sale de los servicios; capital de los socios y préstamo |
| **Legal** | RGPD, AI Act y licencias de modelos | Contrato de encargado del tratamiento; solo modelos Apache 2.0 o MIT (Wevelsiep, 2026) |
| **Operativo** | Plazos de memoria y GPU; soporte presencial que no escala | Plazo de entrega en lugar de stock; soporte remoto en toda España |
| **Mercado** | Grandes como PcComponentes entran con más recursos | Especialización por sector y relación de mantenimiento |

**En cifras** (estimación propia con el presupuesto):

- Hay que financiar unos **60.000 €**, la pérdida del primer año. Una combinación posible es unos 20.000 € de los socios y un préstamo de 40.000 € de la línea Jóvenes Emprendedores de ENISA, que presta de 25.000 a 75.000 € si la empresa aporta fondos propios de al menos la mitad (González, 2025).
- **Cada cliente nuevo deja unos 2.300 €** (800 € del equipo y 1.500 € de la puesta en marcha), más **1.200 € al año de mantenimiento**. El año en que entra paga de media medio año de cuota, porque los clientes entran repartidos a lo largo del año.
- **En el año 2 bastan unos 21 clientes nuevos para cubrir gastos:** los gastos son unos 76.300 €, los 15 clientes del primer año pagan 18.000 € de cuota y cada cliente nuevo deja unos 2.900 €.
- El escenario de mercado del pitch, unos 32 equipos al año, está por encima de ese equilibrio: **AIComp es viable, pierde el primer año y recupera la inversión en el tercero**. El mantenimiento recurrente es la pieza clave.

**Si los componentes siguen subiendo** (la DDR5 costaba en julio de 2026 un 448 % más que un año antes; Equipo Editorial blog COOLMOD, 2026): modelos más pequeños y cuantizados, gamas más baratas y, en último caso, solo servicios sobre el equipo del cliente. **Si cambia la IA:** más peso de la puesta en marcha y del mantenimiento, el mismo servicio sobre una nube europea y un catálogo de modelos que no dependa de un solo fabricante.

## 11. Cómo trabajamos

- **Scrum con Kanban:** tres sprints de una semana con roles fijos, revisiones con el profesor y una retrospectiva.
- **Tablero:** [AIComp – Board](https://github.com/users/DaniRZ10/projects/1) en GitHub Projects, con las columnas Backlog, To Do (sprint), In Progress, Blocked, Review y Done. Cada tarea es una issue escrita como historia de usuario, con un único responsable, y las tarjetas avanzan solas al abrir y fusionar su PR.
- **Gitflow:** ramas `main`, `develop` y `feature/<issue>-<nombre>`; nada se sube directamente a `main` ni a `develop`.
- **Revisión en dos pasos:** cada persona manda su diff a Dani, Product Owner y responsable del repositorio, antes del push; con su OK abre la PR con la plantilla rellena, y solo él la aprueba y la fusiona.
- **Commits** en inglés con Conventional Commits, contenido en español y fuentes en APA 7.

## 12. Retrospectiva

Retrospectiva Sailboat de toda la fase, hecha en [FigJam](https://www.figma.com/board/zJ6QtuY68k8u57T5E9LlMJ/AIComp-%E2%80%93-Retrospectiva-Sailboat?node-id=0-1). Los cuatro destacan como principal viento el flujo de trabajo (ramas, revisión previa y PR), y la roca más clara es que toda la revisión depende de una sola persona. Informe completo en [retrospective.md](retrospective.md).

## 13. Plan de desarrollo

La fase de planificación (octubre a diciembre de 2026) es el **Sprint 0**. El calendario lo fija el profesor en la especificación del proyecto (curso 2026/2027):

| Hito | Fecha |
| --- | --- |
| Arranque del Sprint 1 | 14 de diciembre de 2026 |
| Vacaciones de Navidad | 24 de diciembre–10 de enero |
| Vuelta: Sprint 2 | 11 de enero de 2027 |
| **Entrega del MVP** | **19 de febrero** |
| Presentaciones del MVP | 22 de febrero |
| Revisiones del MVP | 23–25 de febrero |
| Arranque post-MVP | 1 de marzo |
| Borrador de la memoria final | 24 de abril |
| Memoria final | 7 de mayo |
| Defensa | 14 de mayo |

Hasta el MVP trabajamos en **siete sprints de una semana**, con revisión del profesor al cierre de cada uno. Desde ahora se trabaja con una rama por funcionalidad nueva, no por issue.

| Sprint | Fechas | Qué entra |
| --- | --- | --- |
| 1 | 14–23 de diciembre | E0 base técnica (estructura, API, frontend, base de datos y guía de estilo); diagrama de casos de uso general y E-R |
| 2 | 11–17 de enero | E1 registro, inicio y cierre de sesión, roles y rutas protegidas |
| 3 | 18–24 de enero | E3 Catálogo, con su gestión desde el panel y la API externa |
| 4 | 25–31 de enero | E4 Configurador |
| 5 | 1–7 de febrero | E5 Presupuesto y carrito; E2 portada y pie legal con cookies |
| 6 | 8–14 de febrero | E6 confirmar el pedido, pago simulado y estados del pedido desde el panel |
| 7 | 15–19 de febrero | E7 Área de cliente; auditoría de accesibilidad y responsive; entrega del MVP |

El **MVP** cubre lo que se evalúa en la entrega de febrero: cliente (React), servidor (API REST propia en Laravel, base de datos y una API externa) e interfaces (responsive, accesible y con guía de estilo). Es el recorrido completo: entrar, configurar, presupuestar, pedir y seguir el pedido. De **marzo a mayo** van el despliegue, las historias deseables y la memoria: recuperar la contraseña, páginas por sector, "cómo funciona" y contacto, la edición de reglas desde el panel, los avisos por correo, la logística simulada y los servicios contratados en el área de cliente. Si vamos con retraso, lo deseable pasa a marzo y la fecha no se mueve. La velocidad real se mide al cerrar el Sprint 1 y se recoloca el resto.

---

## Anexos

| Parte | Anexo |
| --- | --- |
| Necesidad, solución, diferenciación y viabilidad | [01-need.md](../sprint-1/01-need.md) · [02-solution.md](../sprint-1/02-solution.md) · [03-innovation.md](../sprint-1/03-innovation.md) · [04-feasibility.md](../sprint-1/04-feasibility.md) |
| Módulos, recursos humanos y recursos materiales | [01-modules.md](../sprint-2/01-modules.md) · [02-human-resources.md](../sprint-2/02-human-resources.md) · [03-material-resources.md](../sprint-2/03-material-resources.md) |
| Presupuesto | [aicomp-budget.xlsx](../budget/aicomp-budget.xlsx) |
| Diseño y calidad | [01-architecture.md](../sprint-3/01-architecture.md) · [02-wireframes.md](../sprint-3/02-wireframes.md) · [03-quality.md](../sprint-3/03-quality.md) |
| Revisiones con el profesor | [Acta 1](../sprint-1/review-minutes.md) · [Acta 2](../sprint-2/review-minutes.md) |
| Retrospectiva | [retrospective.md](retrospective.md) |
| Presentación final | [presentation.pdf](presentation.pdf) |
| Análisis del sector (Tarea 1) | [pitch.md](../../pitch.md) |

## Referencias

- AIHARD. (s. f.). *Consultoría de IA para empresas en Barcelona*. Recuperado el 10 de noviembre de 2026, de https://www.aihard.es/es/servicios
- Andrés, R. (2026, 13 de octubre). *PcComponentes ha encontrado una forma de exprimir el auge de la IA sin necesidad de apostarlo todo al hardware*. Xataka. https://www.xataka.com/robotica-e-ia/uno-mayores-distribuidores-hardware-espana-ha-tenido-idea-para-seguir-creciendo-convertirse-dell
- Chrome for Developers. (2019, 19 de septiembre). *Lighthouse performance scoring*. https://developer.chrome.com/docs/lighthouse/performance/performance-scoring
- Cloudian. (2026, 3 de marzo). *Enterprise survey finds 93% are repatriating AI workloads or evaluating a move away from public cloud* [Nota de prensa]. https://cloudian.com/press/enterprise-repatriating-ai-workloads/
- eesel AI. (2026, 7 de mayo). *Copilot pricing 2026: Business, Enterprise plans compared*. https://www.eesel.ai/blog/copilot-pricing
- Equipo Editorial blog COOLMOD. (2026, 15 de septiembre). *Por qué ha subido el precio de la RAM y qué implica para quienes quieren comprar un PC*. Blog COOLMOD. https://www.coolmod.com/blog/categorias/componentes/por-que-ha-subido-el-precio-de-la-ram-y-que-implica-para-quienes-quieren-comprar-un-pc/
- Europa Press. (2025, 22 de octubre). *Economía.- El 21,1% de empresas en España de 10 o más empleados usó la IA en el primer trimestre del año, según el INE*. Bolsamanía. https://www.bolsamania.com/noticias/empresas/economia--el-211-de-empresas-en-espana-de-10-o-mas-empleados-uso-la-ia-en-el-primer-trimestre-del-ano-segun-el-ine--21080387.html
- González, G. (2025, 30 de mayo). *Línea ENISA para jóvenes emprendedores*. Legálitas. https://www.legalitas.com/actualidad/enisa-jovenes-emprendedores
- GPU PRIX. (s. f.). *RTX PRO 6000 Blackwell price in Spain: History, deals & specs*. Recuperado el 18 de octubre de 2026, de https://gpuprix.com/spain/gpus/rtx-pro-6000-blackwell
- JobRise Team. (2026, 20 de mayo). *Salario Developer Junior en España 2026*. JobRise. https://jobrise.io/es/blog/salario-developer-junior-espana-2026/
- Laravel. (s. f.). *Plans and pricing*. Laravel Cloud. Recuperado el 12 de noviembre de 2026, de https://laravel.com/cloud/docs/pricing
- Navalon Pascual, E. (2026, 17 de febrero). *¿Cuánto gana un Técnico en Sistemas Microinformáticos 2026?* ILERNA. https://www.ilerna.es/blog/salario-sistemas-microinformaticos-redes
- Supabase. (s. f.). *Pricing & fees*. Recuperado el 19 de noviembre de 2026, de https://supabase.com/pricing
- Wevelsiep, T. (2026, 12 de octubre). *Open LLM licences for commercial use: Apache 2.0, MIT, Llama, Qwen, Mistral*. WZ-IT. https://wz-it.com/en/knowledge/ki/open-llm-licenses-commercial-use/

El resto de referencias, en cada anexo y en la hoja Fuentes del presupuesto.
