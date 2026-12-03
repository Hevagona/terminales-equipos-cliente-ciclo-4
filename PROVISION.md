# Documentación del Aprovisionamiento (`PROVISION.md`)

**Punto de partida:** El playbook de pruebas `provisionar.yml` parte del trabajo inicial en este repositorio (commit `9de0c55`), completado posteriormente con la instalación de la aplicación, su entorno virtual y la inicialización idempotente de la base de datos (commit `70a6977`). A partir de ese esquema se construyó `produccion.yml` para aislar producción en el mismo servidor.

---

## 1. Explicación de los playbooks (estado deseado e idempotencia)

A diferencia de un script paso a paso (`bash`), Ansible describe el **estado final** que debe tener el servidor. Si el recurso ya está en ese estado, Ansible no lo modifica (`ok`).

* **Lectura y validación del secreto (`lookup` y `assert`):**
  - `lookup('ansible.builtin.env', 'REGISTRO_CLAVE')` (y `REGISTRO_CLAVE_PROD` en producción) lee la clave directamente desde la memoria del entorno, sin escribirla en el repositorio.
  - `ansible.builtin.assert` detiene la ejecución de inmediato si la clave está vacía (y en `produccion.yml`, también si la clave de producción es igual a la de pruebas).
* **Paquetes del sistema (`ansible.builtin.package`):**
  - Asegura que `python3-venv` y `sqlite3` estén presentes (`state: present`).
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

**1.ª corrida (`ansible-playbook provisionar.yml`):**
```text
PLAY RECAP
localhost                  : ok=13   changed=1    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0
```

**2.ª corrida (`ansible-playbook provisionar.yml`):**
```text
PLAY RECAP *************************************************************************************************************
localhost                  : ok=13   changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0
```

**Prueba negativa sin clave (`env -u REGISTRO_CLAVE ansible-playbook provisionar.yml`):**
```text
PLAY RECAP
localhost                  : ok=2    changed=0    unreachable=0    failed=1    skipped=0    rescued=0    ignored=0
```

### Ambiente de producción (`produccion.yml`)

**1.ª corrida (`ansible-playbook produccion.yml`):**
```text
PLAY RECAP *************************************************************************************************************
localhost                  : ok=14   changed=7    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

**2.ª corrida (`ansible-playbook produccion.yml`):**
```text
PLAY RECAP *************************************************************************************************************
localhost                  : ok=14   changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

**Prueba negativa con clave igual (`REGISTRO_CLAVE_PROD="$REGISTRO_CLAVE" ansible-playbook produccion.yml`):**
```text
TASK [La clave de produccion esta definida y es distinta a la de pruebas] **********************************************
fatal: [localhost]: FAILED! => {"assertion": "registro_clave_prod != registro_clave_pruebas", "changed": false, "evaluated_to": false, "msg": "Falta REGISTRO_CLAVE_PROD o es igual a REGISTRO_CLAVE. Definela como secreto distinto en Codespaces (Settings > Codespaces > Codespaces secrets) y abre un Codespace nuevo, o en esta terminal: read -s REGISTRO_CLAVE_PROD && export REGISTRO_CLAVE_PROD\n"}

PLAY RECAP *************************************************************************************************************
localhost                  : ok=2    changed=0    unreachable=0    failed=1    skipped=0    rescued=0    ignored=0
```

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

1. **Cero secretos en el repositorio:** Ninguna clave real se guarda en el código, playbooks ni archivos de ejemplo. Las claves viven únicamente en variables de entorno (`REGISTRO_CLAVE` y `REGISTRO_CLAVE_PROD`).
2. **Protección en tiempo de ejecución:**
   - Ansible oculta la salida de la tarea que crea `registro.env` mediante `no_log: true`.
   - El archivo `registro.env` tiene permisos `0600` y su carpeta `0750`, por lo que ningún otro usuario sin privilegios puede leerlo (`Permission denied`).
3. **Inspección segura:** El script `inspeccionar.sh` enmascara el valor de la variable con `sed`, imprimiendo `REGISTRO_CLAVE=[ENMASCARADO]` en lugar del secreto real.
4. **Auditoría del historial de Git (`git grep`):**
   - Comando ejecutado en el Codespace: `git grep -n "REGISTRO_CLAVE=" HEAD`
   - Salida obtenida:
     ```text
     [COMPLETAR: pega aquí la salida real de git grep -n "REGISTRO_CLAVE=" HEAD]
     ```
   - Estado del historial anterior: `[COMPLETAR: indica si hubo alguna clave vieja en commits anteriores y si se rotó por una nueva, o si nunca se subió ninguna clave real]`.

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
  - `[COMPLETAR: escribe aquí qué revisaste, ajustaste o rechazaste de las propuestas de la IA — por ejemplo, decisiones sobre el arranque en el puerto 5001, ajustes en el README o correcciones tras probar]`

* **Qué verifiqué yo en un Codespace nuevo (comandos y salidas):**
  - `[COMPLETAR: resume qué comandos corriste tú mismo en el Codespace nuevo (instalación de Ansible, doble corrida de provisionar.yml y produccion.yml, pruebas de permisos y arranque de las dos apps en los puertos 5000 y 5001) y qué viste]`
