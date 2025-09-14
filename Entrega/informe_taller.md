# 📄 Informe Técnico del Taller 4

## 🔖 Taller infraestructura
_Taller 4 - [Infraestructura de la empresa Muebles Camacho ]_

## 👥 Integrantes del equipo
- Andrey Esteban Conejo Gómez
- Juan Miguel Dimate
- Luis Santiago Galvis

## 🧠 Descripción general del trabajo
El objetivo del taller fue construir el mapa lógico y/o físico de la infraestructura tecnológica del sistema base de RedExpress y nuestra empresa (Muebles Camacho). Realizar un diagnóstico completo de debilidades, cuellos de botella y oportunidades de mejora. La actividad se desarrolló mediante un enfoque sistemático de análisis arquitectónico, comenzando con la comprensión del contexto empresarial (gestión de paquetes y rastreo de envíos) y la infraestructura híbrida existente.

Por parte de nuestra empresa Muebles Camacho se desarrolló mediante el análisis del flujo de información desde la solicitud inicial del cliente hasta la entrega del producto terminado, identificando los sistemas, actores y procesos involucrados.

## 🔧 Proceso de desarrollo
Enfoque centrado en el flujo de información: Se priorizó mapear cómo fluye la información desde el cliente hasta la producción, identificando sistemas y touchpoints críticos
Separación por dominios funcionales: Se agruparon los componentes en dominios (comunicación, gestión de datos, diseño, producción) para facilitar el análisis
Identificación de sistemas legacy: Se reconoció el uso de Excel como sistema central de gestión, típico en empresas manufactureras pequeñas y medianas.

## 🧩 Análisis del modelo propuesto
Incluya un análisis sobre:
Estructura del modelo:
El modelo se estructura en 5 dominios principales:

Usuarios Finales: Los 3 actores clave del proceso (Cliente, Administrador, Diseñador)
Canales de Comunicación: WhatsApp y Email como medios de interacción
Sistemas de Gestión: Excel como base de datos y sistemas CAD para diseño
Área de Producción: Taller físico con procesos manuales
Infraestructura: Servicios de conectividad y cloud


## 📋 Tabla de actores, entidades o componentes (si aplica)


| Nombre del elemento      | Tipo                  | Descripción                                                  | Responsable              |
|--------------------------|-----------------------|--------------------------------------------------------------|--------------------------|
| Cliente                  | Actor                 | Persona interesada en adquirir muebles personalizados        | Cliente externo          |
| Administrador            | Actor                 | Encargado de registrar información del pedido y coordinar proceso | Personal interno         |
| Diseñador                | Actor                 | Profesional que diseña planos según requerimientos del contrato | Personal especializado   |
| WhatsApp                 | Canal de Comunicación | Canal principal de comunicación cliente-administrador        | Proveedor externo        |
| Email                    | Canal de Comunicación | Envío formal de detalles del proyecto y documentación        | Proveedor externo        |
| Excel Database           | Sistema de Información| Repositorio central de órdenes, materiales e inventario      | Microsoft/IT interno     |
| AutoCAD & SketchUp       | Sistema de Diseño     | Software especializado para planos y modelado 3D             | Autodesk/Trimble         |
| Taller de Producción     | Proceso Físico        | Área de fabricación manual con control de calidad            | Equipo de producción     |
| Internet System          | Infraestructura       | Conectividad para servicios cloud y comunicaciones           | Proveedor ISP            |




## 🔍 Investigación complementaria
### Tema investigado:
(Ej: Buenas prácticas BPMN, comparación TOGAF vs C4, principios de seguridad STRIDE, etc.)

### Resumen:
La investigación se enfocó en estrategias de modernización tecnológica para empresas manufactureras pequeñas y medianas que operan con sistemas tradicionales como Excel y procesos manuales. Según estudios de McKinsey, el 70% de las PYME manufactureras aún dependen de hojas de cálculo para gestión operativa, pero las que implementan sistemas ERP básicos experimentan mejoras del 15-25% en eficiencia operativa [1]. Se analizaron soluciones como Odoo, ERPNext y Monday.com que ofrecen funcionalidades ERP a costos accesibles para empresas como Muebles Camacho.
Adicionalmente, se investigaron mejores prácticas de integración entre sistemas CAD y ERP en la industria del mueble. La investigación reveló que empresas similares logran reducciones del 30% en tiempo de cotización al integrar sistemas de diseño con bases de datos de materiales y costos [2]. Esto es especialmente relevante para Muebles Camacho, donde actualmente existe una desconexión entre el sistema Excel (gestión) y los sistemas CAD (diseño), generando potenciales errores y duplicación de trabajo.
La relevancia con el taller radica en que Muebles Camacho representa un caso típico de empresa manufacturera tradicional que puede beneficiarse significativamente de una modernización tecnológica gradual. Los hallazgos de la investigación fueron fundamentales para identificar oportunidades de mejora en la arquitectura actual, especialmente la integración entre sistemas de gestión y diseño, y la automatización de procesos de cotización.

## 📚 Referencias
[1] McKinsey & Company. "Digital Manufacturing: The Revolution Will Be Virtualized". Manufacturing & Supply Chain, 2022. https://www.mckinsey.com/capabilities/operations/our-insights/digital-manufacturing-the-revolution-will-be-virtualized
[2] Deloitte. "Small and Medium Enterprise Digital Transformation Study". Technology Consulting, 2023. https://www2.deloitte.com/global/en/insights/topics/digital-transformation.html
[3] Odoo S.A. "ERP for Manufacturing Companies". Official Documentation, 2024. https://www.odoo.com/page/manufacturing
[4] Autodesk. "CAD to ERP Integration Best Practices". Manufacturing Solutions, 2023. https://www.autodesk.com/solutions/cad-integration
[5] Aberdeen Group. "ERP in Small Manufacturing: 2023 Benchmark Report". Industry Analysis, 2023.
[6] Microsoft. "Excel to Power Platform Migration Guide". Business Applications, 2024. https://docs.microsoft.com/en-us/power-platform/guidance/excel-migration

---

_Este documento hace parte de la entrega del taller X del curso AREM (Arquitectura Empresarial) - Universidad de La Sabana._
