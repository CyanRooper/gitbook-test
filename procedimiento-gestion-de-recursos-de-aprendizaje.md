# Procedimiento Gestión de Recursos de Aprendizaje

## Objetivo

Velar por la correcta definición de los estándares de recursos de aprendizaje de los programas de estudio y programas formativos de educación continua asociados a trayectorias formativo-laborales, asegurando su pertinencia, calidad y disponibilidad; según el cumplimiento de criterios definidos y el análisis de nformación de uso y brechas.

## Alcance

Aplica a las Corporaciones Instituto Profesional y Centro de Formación Técnica INACAP, en todas las materias relativas a la definición de estándares bibliográficos, licencias de software, equipamiento y otros recursos de aprendizaje, levantamiento de necesidades y brechas bibliográficas y de equipamiento, instalación de recursos y seguimiento a las coberturas bibliográficas y de equipamiento de los programas formativos de educación superior y de educación continua, para todas las jornadas y modalidades en que la institución defina ofrecer sus programas asociados a las trayectorias formativo-laborales.

<pre class="language-mermaid"><code class="lang-mermaid">---
title: Uso, Mantención y Seguimiento a Coberturas
---
flowchart LR
DC[Director de Carrera]
<strong>RAI([Recursos de Aprendizaje e
</strong>Implementación])
RADG([Recursos de Aprendizaje con
disponibilidad gestionada])
D1{+}
A12[A12 - Hacer uso de los 
recursos de aprendizaje]
A13[A13 - Monitorear 
disponibilidad de los 
recursos]
A14[A14 - Realizar
seguimiento a las 
coberturas]
A15[A15 - Realizar mantención 
del equipamiento 
académico]
DCJBADR[Director de Carrera,
Jefe Biblioteca,
ADR]
IC@{"shape": "doc", "label": "Informes de Cobertura"}
RAI --> D1
D1 --> DC
D1 --> DCJBADR
DC --> A12
DC --> A15
DC --> IC
DCJBADR --> A13
A12 --> RADG
A13 --> RADG
A14 --> RADG
A15 --> RADG
</code></pre>
