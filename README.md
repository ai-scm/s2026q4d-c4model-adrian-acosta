# Control de Dailies de Acme Corp

## Entendimiento de los niveles C4

Antes de este ejercicio no conocía el modelo C4. Me parece interesante porque permite que personas técnicas y personas ajenas al rubro compartan un entendimiento del sistema: cada nivel agrega detalle sin perder de vista la visión general.

- **C1 - Contexto:** muestra el sistema como una caja y quién lo usa o con qué sistemas externos se comunica. Sirve para delimitar el alcance y las interacciones principales.
- **C2 - Contenedores:** abre esa caja para mostrar las aplicaciones y almacenes de datos ejecutables, sus responsabilidades y cómo se comunican.
- **C3 - Componentes:** amplía un contenedor para mostrar las piezas principales de software que colaboran para cumplir sus responsabilidades.

## Diagramas C4

### C1 - Contexto

![Diagrama C1 - Contexto](./img/C1-contexto.drawio.png)

### C2 - Contenedores

![Diagrama C2 - Contenedores](./img/C2-contenedores.drawio.png)

### C3 - Componentes

![Diagrama C3 - Componentes](./img/C3-componentes.drawio.png)

## Lógica de diseño

La solución mantiene el alcance pequeño: una aplicación de backend (`Daily Bot API`) integrada con Microsoft Teams y una base de datos PostgreSQL. Los integrantes reciben una tarjeta diaria con tres campos —qué hicieron ayer, qué harán hoy y si tienen bloqueos—; la aplicación valida la respuesta y guarda el reporte. PostgreSQL conserva también los integrantes y horarios configurados. Teams es la interfaz de respuesta y el canal compartido de lectura; Microsoft Entra ID proporciona la identidad corporativa.

Dentro del servicio, un programador envía los avisos y al cierre de la ventana compara los integrantes esperados con los reportes recibidos para detectar ausencias. El detector de estancamiento consulta los tres reportes consecutivos más recientes de cada persona y genera una alerta cuando se repite el tema principal; tanto los reportes recibidos como las alertas se publican en el canal del equipo. Se propone Node.js con Teams Bot Framework para recibir actividades y tarjetas, y Microsoft Graph para publicar en Teams; son tecnologías asumidas para concretar la integración, mientras que PostgreSQL ofrece persistencia relacional sencilla para los datos estructurados.
