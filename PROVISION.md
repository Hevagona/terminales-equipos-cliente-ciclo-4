# Documentación del Aprovisionamiento (`PROVISION.md`)

**Punto de partida:** El playbook de pruebas `provisionar.yml` parte del trabajo inicial en este repositorio (commit `9de0c55`), completado posteriormente con la instalación de la aplicación, su entorno virtual y la inicialización idempotente de la base de datos (commit `70a6977`). A partir de ese esquema se construyó `produccion.yml` para aislar producción en el mismo servidor.

---

## 1. Explicación de los playbooks (estado deseado e idempotencia)

A diferencia de un script paso a paso (`bash`), Ansible describe el **estado final** que debe tener el servidor. Si el recurso ya está en ese estado, Ansible no lo modifica (`ok`).

* **Lectura y validación del secreto (`lookup` y `assert`):**
  - `lookup('ansible.builtin.env', 'REGISTRO_CLAVE')` (y `REGISTRO_CLAVE_PROD` en producción) lee la clave directamente desde la memoria del entorno, sin escribirla en el repositorio.
  - `ansible.builtin.assert` detiene la ejecución de inmediato si la clave está vacía (y en `produccion.yml`, también si la clave de producción es igual a la de pruebas).
* **Paquetes del sistema (`ansible.builtin.apt`):**
  - Asegura que `python3-venv` y `sqlite3` estén presentes (`state: present`).
  - Usa `update_cache: true` para actualizar la caché de paquetes antes de instalar las dependencias del sistema.
* **Usuarios y grupos de servicio (`group` y `user`):**
  - Crea `registro` (pruebas) y `registro-prod` (producción) como usuarios de sistema (`system: true`), sin carpeta personal (`create_home: false`) y sin consola interactiva (`shell: /usr/sbin/nologin`). Así cada app solo tiene permisos sobre lo suyo.
* **Carpetas aisladas (`file` con `mode: "0750"`):**
  - `/opt/registro` pertenece a `registro` y `/opt/registro-prod` pertenece a `registro-prod`. El modo `0750` permite acceso total al dueño, lectura/entrada al grupo y **ningún permiso** a otros usuarios del sistema.
* **Archivo de configuración sensible (`copy` con `mode: "0600"` y `no_log: true`):**
  - Crea `registro.env` con `TZ=America/Bogota`, `REGISTRO_DB` y `REGISTRO_CLAVE`. El modo `0600` restringe lectura y escritura únicamente al usuario dueño, y `no_log: true` evita que Ansible muestre la clave en pantalla o registros.
* **Código, entorno virtual y base de datos (`copy`, `pip`, `command`):**
  - Copia `app.py`, `crear_db.py` y `requirements.txt`.
  - Crea un entorno virtual (`venv`) aislado para cada ambiente e instala las dependencias fijadas.
  - Ejecuta `crear_db.py` usando el parámetro `creates: .../registro.db`, lo que evita recrear o sobrescribir la base de datos en corridas futuras.
* **Visita de verificación solo en pruebas (`register` y `when`):**
  - En `provisionar.yml`, primero consulta `SELECT COUNT(*) FROM visitas;` y guarda el resultado con `register: conteo_visitas` (`changed_when: false`).
  - Solo inserta `"Visita de verificacion"` cuando `conteo_visitas.stdout == "0"`. Así la visita inicial no se duplica al repetir el playbook.
  - En `produccion.yml` se omiten estas tareas para que producción arranque completamente limpia, sin datos ficticios.

---

## 2. Verificación de idempotencia

### Ambiente de pruebas (`provisionar.yml`)

**Codespace nuevo — primera corrida:**
`ok=15 changed=5 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0`

**Codespace nuevo — segunda corrida:**
`ok=14 changed=0 unreachable=0 failed=0 skipped=1 rescued=0 ignored=0`

### Ambiente de producción (`produccion.yml`)

**Codespace nuevo — primera corrida:**
`ok=13 changed=9 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0`

**Codespace nuevo — segunda corrida:**
`ok=13 changed=0 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0`

Las segundas ejecuciones de ambos playbooks terminaron con `changed=0`, lo que demuestra su idempotencia.

### Pruebas negativas documentadas anteriormente

**Prueba sin clave (`REGISTRO_CLAVE`):** `ok=2 changed=0 failed=1`. El playbook detuvo la ejecución al faltar la clave.

**Producción con claves iguales:** `ok=2 changed=0 failed=1`. La validación rechazó el uso de la misma clave para pruebas y producción.

Estas dos pruebas negativas corresponden a evidencias anteriores del proyecto y no se presentan como pruebas repetidas en el Codespace nuevo.

---

## 3. Tabla de alcance (qué doy por hecho del ambiente)

| Aspecto | Qué asume el kit (fuera de Ansible) | Qué garantiza el playbook (dentro de Ansible) |
| :--- | :--- | :--- |
| **Sistema operativo** | Servidor Linux Ubuntu 24.04 (como GitHub Codespaces) con `apt` funcional. | Instalación idempotente de `python3-venv` y `sqlite3`. |
| **Privilegios** | El usuario que ejecuta `ansible-playbook` tiene acceso `sudo` (`become: true`). | Creación de usuarios de sistema sin login (`registro` y `registro-prod`) para correr las apps con mínimo privilegio. |
| **Python y Ansible** | Python 3 y `pip` instalados; el operador instala `requirements-infra.txt` y agrega `~/.local/bin` al `PATH`. | Creación de los entornos virtuales aislados (`/opt/registro/venv` y `/opt/registro-prod/venv`) e instalación de `requirements.txt`. |
| **Red / Conectividad** | Acceso a internet durante el aprovisionamiento para descargar paquetes `apt` y `pip`. | Despliegue reproducible con versiones fijadas (`==`). |
| **Secretos** | El operador define `REGISTRO_CLAVE` y `REGISTRO_CLAVE_PROD` (distintas) en el entorno o Codespaces Secrets. | Validación temprana (`assert`), escritura en `registro.env` con permisos `0600` y ocultamiento de logs (`no_log: true`). |
| **Ejecución y puertos** | Arranque manual de cada proceso Flask en terminales distintas (puertos `5000` y `5001`). | Archivos de entorno (`registro.env`) listos para ser cargados por cada usuario sin mezclar rutas ni bases de datos. |

---

## 4. Tratamiento de datos sensibles

1. **Cero secretos en el repositorio:** En los archivos y commits inspeccionados no se encontraron claves reales. Las claves se suministran mediante variables de entorno o Codespaces Secrets y se escriben en los archivos de entorno durante el aprovisionamiento, protegidos con permisos `0600`.
2. **Protección en tiempo de ejecución:**
   - Ansible oculta la salida de la tarea que crea `registro.env` mediante `no_log: true`.
   - El archivo `registro.env` tiene permisos `0600` y su carpeta `0750`, por lo que ningún otro usuario sin privilegios puede leerlo (`Permission denied`).
3. **Inspección segura:** El script `inspeccionar.sh` enmascara el valor de la variable con `sed`, imprimiendo `REGISTRO_CLAVE=[ENMASCARADO]` en lugar del secreto real.
4. **Auditoría del historial de Git (`git grep`):**
   - Comando utilizado para buscar referencias en el repositorio: `git grep -n -I -E "REGISTRO_CLAVE(_PROD)?=" HEAD -- .`, con los valores ocultos al revisar los resultados.
   - Resumen de los resultados (no es una transcripción literal de la terminal):
     ```text
     La búsqueda encontró referencias a las variables de entorno y ejemplos de configuración. Los valores de las claves no se muestran.
     ```
   - Estado del historial anterior: `Se inspeccionaron archivos de los commits 9ab9daa, d46ce6c y 2ed93f9. En los contenidos revisados no se encontraron claves reales, sino referencias y ejemplos. Esta revisión no constituye una auditoría exhaustiva de todos los objetos del historial.`.

---

## 5. Uso de IA

* **Qué le pedí a la IA (resumen por archivo):**
  - `planning.md`: estructurar el plan paso a paso de finalización del proyecto según el diagnóstico inicial y la guía del curso.
  - `requirements-infra.txt`: fijar la versión de `ansible-core` (`2.17.6`).
  - `provisionar.yml`: completar el playbook de pruebas con la copia de la app, entorno virtual, base de datos y visita inicial idempotente.
  - `produccion.yml`: diseñar el playbook de producción segmentado (`registro-prod`, `/opt/registro-prod`, `REGISTRO_CLAVE_PROD` distinta y base sin datos de prueba).
  - `inspeccionar.sh`: limpiar encabezado duplicado manteniendo el enmascaramiento de la clave.
  - `README.md`, `PROVISION.md` y `VERIFICACION_AMBIENTES.md`: redactar la guía de reconstrucción desde cero y las plantillas de documentación técnica para completar con las salidas reales del Codespace.

* **Qué cambié o rechacé de lo que propuso:**
  - `Revisé los comandos de arranque de las dos aplicaciones. Ajusté el comando de producción para cargar correctamente su archivo de entorno y ejecutar Flask en el puerto 5001. También corregí el README después de probar el comando. Revisé y actualicé la documentación de equivalencia de ambientes con los resultados reales.`

* **Qué verifiqué yo en un Codespace nuevo (comandos y salidas):**
  - Reconstruí y probé el proyecto en un Codespace nuevo con Ubuntu 24.04.5 LTS y `ansible-core 2.17.6`.
  - Ejecuté `provisionar.yml` dos veces: primera corrida `ok=15 changed=5 failed=0`; segunda corrida `ok=14 changed=0 failed=0`.
  - Ejecuté `produccion.yml` dos veces: primera corrida `ok=13 changed=9 failed=0`; segunda corrida `ok=13 changed=0 failed=0`.
  - Comprobé los permisos de los archivos `registro.env` (`0600`) y de sus directorios (`0750`), así como la separación de usuarios y el rechazo de acceso de `registro` a los archivos de producción.
  - Inicié las dos aplicaciones y comprobé que respondieran correctamente: pruebas en el puerto `5000` y producción en el puerto `5001`, ambas con respuesta HTTP `200`.
  - Durante una prueba manual del formulario se registró una visita en la base de producción. La base había iniciado con cero registros; esa visita fue producto de la prueba manual y no de una tarea de carga de datos ficticios del playbook.
  - Las pruebas negativas de ausencia de clave y de claves iguales se documentaron por separado en la sección 2, porque corresponden a evidencias anteriores y no se repitieron en el Codespace nuevo.
