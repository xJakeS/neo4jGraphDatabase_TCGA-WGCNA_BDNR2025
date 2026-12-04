# Aplicaciones de Neo4j en redes de coexpresión génica en cáncer

Proyecto final de la asignatura **Bases de Datos No Relacionales**, Facultad de Ingeniería, Universidad de la República (2025).

**Autores:** Jake Sheppard y Mathias Fuidio.

## Descripción

Este proyecto explora el uso de bases de datos orientadas a grafos para representar, integrar y analizar redes biológicas complejas. A partir de datos públicos de RNA-seq del conjunto GSE50760, correspondiente a 18 pacientes con cáncer colorrectal metastásico, se construyeron redes de coexpresión génica para las condiciones normal y tumoral.

Las redes fueron incorporadas a Neo4j mediante el modelo de grafos de propiedades (*Property Graph Model*), integrando información sobre expresión diferencial, módulos de coexpresión, funciones biológicas, oncogenes, genes supresores de tumores y blancos farmacológicos.

El trabajo comprende:

- Preprocesamiento de datos transcriptómicos y análisis de expresión diferencial con DESeq2.
- Construcción de redes de coexpresión y detección de módulos mediante WGCNA.
- Diseño e implementación de una base de datos de grafos en Neo4j Aura.
- Integración de anotaciones funcionales de Gene Ontology e información oncológica y farmacológica de OncoKB.
- Análisis comparativo de conectividad, centralidad (PageRank), comunidades (Louvain) y caminos mínimos mediante Neo4j Graph Data Science y consultas en Cypher.

Los análisis mostraron una menor conectividad y una mayor fragmentación de la red tumoral bajo las condiciones de construcción y filtrado empleadas, así como cambios en la centralidad de genes de interés biológico.

**Tecnologías principales:** R, Python, Neo4j, Cypher y Graph Data Science (GDS).

## Informe y estado del repositorio

**[Consultar el informe final del proyecto (PDF)](./BDNR___neo4j-TCGA.pdf)**

El trabajo académico ya fue realizado. Actualmente, el código fuente se encuentra en proceso de reorganización y documentación para facilitar su publicación y reutilización.

Por el momento, se encuentra disponible el informe final, que incluye el modelo de la base de datos, la descripción de los procedimientos bioinformáticos, ejemplos de consultas en Cypher, los resultados obtenidos y una discusión de las limitaciones del enfoque. Se prevé incorporar los scripts, las consultas y las instrucciones necesarias para reconstruir la base de datos y reproducir los análisis. El repositorio todavía no constituye una implementación ejecutable completa.
