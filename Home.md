****Welcome to the team-svelte-2-comfeco wiki!

## Resumen general

Se desea elaborar una sistema de gestión y organización de Eventos del Community Fest and Code(COMFECO) para su edición 2022, dicho sistema debe poder manejar todo la logística del evento la cual incluye determinar los grupos según parámetros como Participantes, Especialidad (FrontEnd, BackEnd, Diseñador Grafico, Test, etc), Tecnología que representa, Líder de Equipo asi como organizar los detalles correspondientes a este como Fechas del Evento, Nombre, Patrocinadores, Premios, envió de correos, Notificaciones, Etc.

Esta plataforma deberá brindar a los usuarios la posibilidad de registrarse (iniciar sesión) y representar a una tecnología en especifica, según su preferencia, Una vez que el sistema le asigne un equipo, este pueda ver quienes son sus compañeros y poder interactuar con ellos.

Referencia: https://www.notion.so/Proyecto-Comfeco-743483f5b62b40319bbd59fa0bd28bcf

## Lista de características mínimas de la aplicación

- Autenticación
    - Registro de nuevos usuarios
    - Inicio de sesión 
        * Permitir el Registro con (email, facebook, github)
        * Permitir la recuperación de contraseña
    - Validación de token JWT
- Home
    - Banner de Bienvenida
    - Tecnologías a Representar
    - Porqué elegirnos
- Especialidades
    - Página de todas las especialidades React, Vue, Svelte, Etc.
    - Página de cada especialidad que muestre su listado de Equipos y sus integrantes.
- Blog - Info Adicional
    - Información formato Blog
    - Reproductor de video - Sobre anuncios del Evento, Etc.
- Equipo (Se habilitara una vez que sea asignado a un equipo)
    - Página de Equipo, aquí encontrara a su equipo y su información básica (Nombre, correo, país, Idioma)
- Patrocinadores
    - Página de Patrocinadores aquí encontraremos un detalle de todos los patrocinadores del evento, asi como información básica (Redes sociales, Web)  
- Página legal
    - Términos y condiciones
    - Anuncios y/o notas
- Componentes transversales
    - Header (Logo y menú principal)
    - Footer (Copyrigth)

## Aspectos técnicos

- Diseño

    Se utilizará Figma para los componentes visuales de la aplicación 

- Desarrollo

    **Herramientas**:

    - Svelte para el desarrollo de la app con las siguientes librerías:
        - Sapper para el manejo del estado global
        - Axios para el manejo de las peticiones
        - Tailwind para manejar diseño visual
    
    - Data Base (La base de datos será realizada con Firebase)
        - Notas: Firebase nos permite el manejo del BackEnd y sus servicios de una forma escalable

    - GIT como sistema de control de versiones (El código deberá estar en GitHub).
        - Ramas (mínimo):
            - Master: El código aprobado para producción
            - Dev: El código en el ambiente de desarrollo
            
    **API:**

    En el ambiente local de desarrollo se utilizará JSON-server para emular las peticiones a backend. Una vez que el sistema se suba a producción se proporcionará otra URL para hacer las peticiones.

- Despliegue y alojamiento
    - Se evaluará subir el sitio a un VPS propio de la empresa o a un servicio cloud.
    - El equipo de desarrollo tendrá la libertad de proponer el servicio de alojamiento en base a un análisis previo

- Soporte
    - El presente contrato no especifica un soporte posterior a cargo del mismo equipo de desarrollo. Por lo tanto se debe cumplir con todos los estándares de desarrollo de tal manera que el equipo que posteriormente dé soporte a la aplicación no tenga dificultades en su adopción
    - Se recomienda el uso de un Linter (opcional) para la estandarización de código

## Entregables

- Repositorio
- Aplicación en linea
- Documentación
