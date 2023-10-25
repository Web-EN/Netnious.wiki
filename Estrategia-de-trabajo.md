## Contexto

¿Recuerdas esa utopía de git donde cada miembro tiene su propia rama, inserta código, lo fusiona con el principal y continúa trabajando en más funciones?

No estamos haciendo eso, en absoluto. De hecho, nadie hace eso. Lo que suelen hacer los proyectos reales es configurar una estrategia de ramificación de Git (también llamada flujo de trabajo de ramificación). Existen varias estrategias documentadas, como por ejemplo:

- [GitFlow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow): el trabajo se realiza con ramas de características y se fusiona con la rama de desarrollo. Después de algunas funciones, se crea, prepara y fusiona una rama de lanzamiento en la principal. ¿Hay un error en la producción? Una rama de revisión surge de main y se fusiona directamente con main y development.
- [Trunk-based development](https://trunkbaseddevelopment.com/): evita ramas de larga vida. Los desarrolladores colaboran en una única rama llamada 'troncal' (principal), generalmente con técnicas como la programación en pares. Otras ramas son de corta duración por lo que no producen ningún conflicto.
- [GitHub flow](https://docs.github.com/en/get-started/quickstart/github-flow): un flujo de trabajo de propósito general basado en: creación de ramas, cambios, solicitud de extracción, comentarios, revisión/resolución de conflictos y, finalmente, fusión. Todo ello aprovechando al máximo la plataforma GitHub.
- [GitLab flow](https://about.gitlab.com/topics/version-control/what-is-gitlab-flow/): se basa en canalizaciones de DevOps integradas directamente en GitLab. Hay dos bucles de retroalimentación: el bucle interno (para cada cambio) y el bucle externo (para toda la aplicación).
- [Ship/Show/Ask](https://midu.dev/ship-show-ask-estrategia-git/): estrategia bastante simple y controvertida donde, dependiendo de SUS PROPIOS criterios, usted elige cuándo comprometerse directamente con el principal (Enviar), si ejecutar las comprobaciones de CI o no (Mostrar), o cuándo esperar los comentarios de abriendo un PR (Preguntar).

Básicamente, cada estrategia es un conjunto de reglas, integraciones y automatizaciones. Si trabaja solo, realmente no los necesita, ya que están destinados a evitar conflictos, facilitar la comunicación, integrar canales de CI/CD y enviar cambios más rápido para que no interfieran con el resto del equipo.

El flujo de trabajo por el cual nos decidimos fue en el desarrollo basado en tronco, se creará una rama para las actualizaciones o nuevas funcionalidades. Para realizar estos cambios, se crearán "issues", estas son asignadas por los jefes de un equipo o por uno mismo, las issues representan una tarea por hacer y se conectan a una rama de corta duración (dos días máximo), una vez se termina esta tarea, se realiza una pull request y se integra a la main habiendo pasado los tests o haber sido revisado por 2 personas mínimo.
