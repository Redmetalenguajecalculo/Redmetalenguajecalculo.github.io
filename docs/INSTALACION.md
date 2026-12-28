# Instalación y publicación inicial

## 1. Vista previa
Descomprime el ZIP. Abre **index.html** en un navegador. Comprueba los principios, los siete enlaces de navegación, búsqueda, filtro, descarga JSON, cambio de letra y preparación/descarga de una aportación. Si el navegador bloquea el portapapeles, copia manualmente el texto seleccionado. No se publica nada al abrirlo localmente.

## 2. Crear la organización independiente
1. Inicia sesión en https://github.com con tu cuenta. Despliega tu perfil y entra a Organizations; crea una nueva organización con plan gratuito. Identificador sugerido: RedMetaLenguajeCalculo (disponibilidad sin comprobar).
2. Usa un identificador diferente de tu proyecto personal. La organización será titular del nuevo repositorio; evita cuentas compartidas y contraseñas comunes.
3. Dentro de la organización crea **un nuevo repositorio público**, de nombre igual al identificador de la organización seguido de .github.io; ejemplo: redmetalenguajecalculo.github.io. Si prefieres otro nombre de repositorio, GitHub Pages también admite un sitio de proyecto en una subruta.
4. No selecciones ningún plan de pago. Revisa que Issues esté habilitado en Settings > General > Features.

## 3. Cargar archivos
Descomprime el ZIP y conserva su estructura. Carga el contenido de la carpeta red-mlc (no la carpeta exterior) en la raíz del nuevo repositorio. index.html, README.md, .nojekyll, docs/ y .github/ deben estar en la raíz. En la interfaz web usa Add file > Upload files. Si el dispositivo omite archivos ocultos, créalos con Add file > Create new file; introduce la ruta exacta. En computadora puedes usar Git con tu autenticación habitual, desde la carpeta red-mlc:

    git init -b main
    git add .
    git commit -m "Publicación inicial de la Red MLC"
    git remote add origin https://github.com/ORGANIZACION/ORGANIZACION.github.io.git
    git push -u origin main

Sustituye ORGANIZACION por el identificador real. Estos comandos presuponen un repositorio remoto nuevo y vacío; no fuerces un push sobre un repositorio preexistente.

## 4. Habilitar Pages
En el nuevo repositorio: Settings > Pages > Build and deployment > Source: Deploy from a branch. Elige main y /(root), guarda. Espera a que GitHub muestre la URL publicada (puede tardar unos minutos). No contrates servicios. Verifica la página desde un teléfono y desde un navegador sin iniciar sesión.

## 5. Prueba de recepción
Desde la página publicada, crea una aportación indicando claramente que es una prueba. El formulario prepara un documento; pulsa Abrir aportación en GitHub, revisa y confirma allí. Para enviar se requiere cuenta GitHub. Comprueba que aparece en Issues. Etiquétala prueba y ciérrala después. Desde el enlace Historial comprueba los commits. Si usas un dominio personalizado, edita CONFIG.repository en index.html con la URL del repositorio real y vuelve a publicar. No introduzcas claves, tokens ni datos sensibles.

## 6. Solución de problemas
- 404: confirma repositorio correcto, branch main, fuente /(root) e index.html en raíz; revisa el estado de Pages.
- Sin enlace para aportar: abre la URL publicada de GitHub Pages, no la copia local. Comprueba CONFIG.repository si hay dominio personalizado.
- No se abre el formulario de GitHub: comprueba que Issues esté habilitado y que hayas iniciado sesión.
- Texto largo: copia el documento y pégalo en una incidencia nueva.
- Si tu teléfono no permite cargar carpetas, utiliza una computadora o crea los archivos por ruta en la interfaz del repositorio.

Fuentes oficiales consultadas: 
- https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
