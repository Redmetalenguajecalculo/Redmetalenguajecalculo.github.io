# Administración y continuidad independiente

Propuesta operativa para revisión de la comunidad. Los once principios fundacionales aprobados se mantienen en index.html; los siguientes detalles no constituyen un reglamento ya ratificado.

## Funciones, no rangos
- Consultante: consulta sin cuenta ni cuota.
- Aportador: crea un Issue público, con seudónimo si lo desea. Puede aportar un enlace a su propio trabajo, pregunta, hipótesis, referencia o corrección.
- Revisor: explica qué afirmación revisó, con qué evidencia, hipótesis, referencia o demostración; declara conflictos de interés y asistencia de IA.
- Mantenedor: etiqueta, organiza, revisa permisos y opera el repositorio. La función técnica no otorga autoridad matemática.
- Propietario de organización: gestiona accesos y recuperación. Se propone un mínimo de dos propietarios independientes cuando se disponga de personas de confianza.

## Recepción y revisión
1. Cada aportación se registra en Issues. El identificador es el número del Issue. Se conserva el original e historial.
2. Etiquetas sugeridas (crear en Issues > Labels): nivel-0, nivel-1, nivel-2, nivel-3, nivel-4, error-señalado, revisión-pendiente, referencia, proyecto-personal, administración, prueba. Evitar etiquetas personales. Una contribución puede contener afirmaciones en estados distintos: describirlas por separado.
3. Una aportación nueva entra sin validación, no se rechaza solo por falta de prueba. Moderar spam, acoso, información privada o material sin permiso; documentar el motivo cuando sea posible sin divulgar datos sensibles.
4. Nivel 1: argumentos/fuentes explícitos; 2: comprobación reproducible con dominio e hipótesis; 3: revisiones independientes registradas, preferiblemente al menos dos; 4: resultado científico establecido con literatura pertinente y demostración válida. Un caso numérico no prueba un enunciado universal. Un error señalado lleva su propia etiqueta; registrar evidencia, mantener el historial y permitir respuesta. No avanzar por votos, prestigio, IA o dinero.
5. Revisiones en comentario al Issue o nuevo Issue que señale el identificador original. Indicar qué se verificó, método, fuentes, límites y recomendación; la persona autora no debe ser la única revisora de su aporte.
6. Para incorporar una ficha al catálogo, editar el bloque JSON catalog de index.html en una rama. Asignar ID único y rellenar type, title, author, edition, topic, url, status y note. La etiqueta bibliográfica del catálogo no certifica contenido matemático. En una aportación visible en la página, incluir enlace al Issue, versión, autor autorizado, afirmaciones separadas, estado por afirmación y revisión.
7. Abrir un Pull Request (PR) enlazado al Issue; al menos otro mantenedor revisa cambios cuando existan suficientes colaboradores. Publicar por merge después de la revisión. Al inicio, si una sola persona mantiene el sitio, señalar explícitamente que no hubo revisión independiente. No cerrar el Issue por mera discrepancia.
8. Si hay disputa, conservar argumentos, contraejemplos y situación pendiente en vez de resolver por mayoría. Si hace falta corregir o retirar material, publicar el motivo y versión; las restricciones de privacidad pueden exigir retirar datos sensibles del historial.

## Referencias y derechos
Catalogar autor, obra, edición, sección/página, enlace, tipo, fecha de revisión y alcance. Diferenciar fuentes históricas, libros académicos, aplicaciones, opiniones y propuestas. No asignar páginas no verificadas. No copiar libros protegidos: enlazar a fuentes autorizadas. Cada autor conserva la titularidad de su material y declara permisos antes de publicar. Se propone decidir colectivamente una licencia abierta de código y otra de contribuciones textuales; hasta entonces no se presume una licencia general de contenidos de terceros.

## Relevo y respaldo
- Incorporar al menos dos propietarios independientes; cuentas individuales con autenticación de dos factores y recuperación propia. No compartir secretos.
- Mantener permisos mínimos. No depender de la cuenta personal del iniciador para DNS, pagos o automatizaciones. Registrar responsables técnicos, período y cambios de permisos en un Issue de administración.
- Activar protecciones de rama y revisión de cambios si el plan y la configuración lo permiten. Si no están disponibles, acordar el flujo de revisión y documentar excepciones.
- Respaldar regularmente el código mediante git clone --mirror URL y almacenar varias copias en lugares independientes. Un clon no incluye Issues ni comentarios: exportarlos también usando gh issue list --state all --limit 1000 --json number,title,body,state,labels,comments,url (paginar si hay más; repetir para PR y demás metadatos). No almacenar tokens ni datos privados públicamente. Probar restauración de archivos e historial.
- Antes de la salida, comprobar que otro propietario puede invitar colaboradores, publicar una modificación, moderar una incidencia y recuperar una copia; simular un período sin intervención del iniciador. Revisar responsabilidades, referencias y recursos.
- El iniciador solo deja su rol de propietario después de verificar que otras personas aceptan esas responsabilidades, que existe respaldo recuperable y que el nuevo equipo puede operar. Puede conservar una cuenta participante ordinaria. No transferir su proyecto personal.
- Revisar periódicamente los enlaces y los recursos, publicar resultados y gastos. La IA puede ayudar, pero no puede aprobar su propia revisión. Inicialmente la actualización es manual; automatizaciones futuras deben tener controles, responsable y procedimiento de desactivación.

Fuente oficial sobre relevo: https://docs.github.com/en/organizations/managing-organization-settings/transferring-organization-ownership
