# Tarea 1 · El pipeline en CircleCI

Copia del pipeline que corrí en CircleCI para la tarea «Comparación de casos de uso CI/CD», donde pasé a CircleCI mi pipeline de Jenkins.

- **El original** está en `.circleci/` del repo de mi proyecto de titulación, que es privado. Aquí dejo solo el pipeline para que se pueda revisar.
- **`config.yml`:**
  - 15 jobs y 3 workflows: `main`, `selectivo` (ramas `feature/*` y `fase/*`) e `integracion`;
  - caché de npm y de Next.js;
  - matrix con 6 módulos de pruebas en paralelo;
  - los parámetros `simular_fallo` y `sin_cache`;
  - avisos ✅/❌ por Telegram.
- **`modulos.sh`:** reparte los archivos de prueba en los 6 módulos con el mismo criterio que mi librería de Jenkins.
- **Sin secretos:** el token y el chat de Telegram no están en estos archivos. Van en las variables del proyecto en CircleCI.
- **No corre sola:** esta copia necesita el código del proyecto, que no está en este repo.
