# Registro de Visitas

Aplicación web sencilla en Flask para registrar visitantes. Guarda un nombre y la fecha y hora local (`America/Bogota`) en SQLite y muestra la lista de registros.

Este repositorio es un **kit de despliegue reproducible** con Ansible para montar dos ambientes separados en el mismo servidor (Ubuntu 24 / GitHub Codespaces):
- **Pruebas:** usuario `registro`, carpeta `/opt/registro`, puerto `5000`.
- **Producción:** usuario `registro-prod`, carpeta `/opt/registro-prod`, puerto `5001`.

---

## Cómo reconstruir los dos ambientes desde cero

Sigue estos pasos en un **GitHub Codespace nuevo** (Ubuntu 24) en el orden exacto. No necesitas conocer claves de otra persona: debes definir las tuyas propias.

### 1. Definir tus claves secretas (sin guardarlas en archivos)

La aplicación exige una clave secreta para pruebas (`REGISTRO_CLAVE`) y otra **diferente** para producción (`REGISTRO_CLAVE_PROD`). Nunca las escribas dentro del código ni en archivos del repositorio.

Puedes hacerlo de dos formas:

* **Opción recomendada (Codespaces Secrets):**
  Antes de crear el Codespace, ve a tu cuenta de GitHub → **Settings → Codespaces → Codespaces secrets** y crea:
  - `REGISTRO_CLAVE` (clave para pruebas)
  - `REGISTRO_CLAVE_PROD` (una clave distinta para producción)
  *(Dales acceso a este repositorio y luego abre un Codespace nuevo).*

* **Opción en la terminal del Codespace (si no las definiste en GitHub):**
  `read -s` oculta lo que escribes para que no quede visible en pantalla ni en el historial:
  ```bash
  read -s -p "Clave para pruebas: " REGISTRO_CLAVE && echo
  export REGISTRO_CLAVE

  read -s -p "Clave para produccion (distinta): " REGISTRO_CLAVE_PROD && echo
  export REGISTRO_CLAVE_PROD
  ```

Verifica que ambas quedaron cargadas en el entorno (sin mostrar sus valores):
```bash
echo "Pruebas: ${REGISTRO_CLAVE:+definida} | Produccion: ${REGISTRO_CLAVE_PROD:+definida}"
```

### 2. Instalar Ansible (versión fijada)

Instala la herramienta de infraestructura desde `requirements-infra.txt` y agrega `~/.local/bin` al `PATH` para que la terminal encuentre el comando:

```bash
pip install -r requirements-infra.txt
export PATH="$HOME/.local/bin:$PATH"
ansible --version
```

Debes ver `ansible [core 2.17.6]`.

### 3. Montar el ambiente de pruebas (`provisionar.yml`)

Ejecuta el playbook de pruebas **dos veces**:

```bash
ansible-playbook provisionar.yml
ansible-playbook provisionar.yml
```

* **1.ª corrida:** crea el usuario `registro`, la carpeta `/opt/registro` (`0750`), el archivo `/opt/registro/registro.env` (`0600`), el ambiente virtual `/opt/registro/venv`, la base de datos SQLite y una visita inicial de verificación.
* **2.ª corrida (idempotencia):** en el `PLAY RECAP` final debe mostrar **`changed=0`** y **`failed=0`**.

### 4. Montar el ambiente de producción segmentado (`produccion.yml`)

Ejecuta el playbook de producción **dos veces**:

```bash
ansible-playbook produccion.yml
ansible-playbook produccion.yml
```

* **1.ª corrida:** crea el usuario `registro-prod`, la carpeta `/opt/registro-prod` (`0750`), su propio `/opt/registro-prod/registro.env` (`0600`) con `REGISTRO_CLAVE_PROD`, su ambiente virtual propio y una base de datos limpia (sin datos de prueba).
* **2.ª corrida (idempotencia):** en el `PLAY RECAP` final debe mostrar **`changed=0`** y **`failed=0`**.
* *(Nota: si `REGISTRO_CLAVE_PROD` falta o es igual a `REGISTRO_CLAVE`, el playbook se detiene automáticamente).*

### 5. Arrancar las dos aplicaciones

Cada aplicación corre con su propio usuario del sistema y cargando únicamente su propio archivo `registro.env`. Ábrelas en **dos terminales distintas** del Codespace:

* **Terminal 1 — Ambiente de pruebas (puerto `5000`):**
  ```bash
  sudo runuser -u registro -- bash -c 'set -a; . /opt/registro/registro.env; set +a; cd /opt/registro; exec venv/bin/python app.py'
  ```

* **Terminal 2 — Ambiente de producción (puerto `5001`):**
  ```bash
  sudo runuser -u registro-prod -- bash -c 'set -a; . /opt/registro-prod/registro.env; set +a; cd /opt/registro-prod; exec venv/bin/flask --app app run --host 127.0.0.1 --port 5001'
  ```

En la pestaña **PORTS** de Codespaces podrás abrir ambos puertos en el navegador (`Open in Browser`) y confirmar que son independientes y guardan la hora local de Colombia (`America/Bogota`).

### 6. Comprobar el aislamiento y la seguridad

En una tercera terminal puedes verificar la segmentación entre ambientes:

```bash
# 1) Tu usuario normal NO puede leer el secreto de pruebas ni de producción (debe dar Permission denied)
cat /opt/registro/registro.env
cat /opt/registro-prod/registro.env

# 2) El usuario de pruebas (registro) NO puede leer la clave ni tocar la base de datos de producción
sudo runuser -u registro -- test -r /opt/registro-prod/registro.env && echo "SÍ: pruebas puede leer la clave de producción" || echo "NO: acceso denegado"
sudo runuser -u registro -- sqlite3 /opt/registro-prod/registro.db "SELECT nombre FROM visitas;"
sudo runuser -u registro -- sqlite3 /opt/registro-prod/registro.db "DELETE FROM visitas;"

# 3) Inspeccionar el servidor de pruebas sin exponer la clave
sudo bash inspeccionar.sh
```

---

## Documentación técnica del proyecto

* [PROVISION.md](PROVISION.md): explicación tarea por tarea, evidencia de idempotencia, tabla de alcance, tratamiento de datos sensibles y declaración de uso de IA.
* [VERIFICACION_AMBIENTES.md](VERIFICACION_AMBIENTES.md): pruebas de acceso cruzado (segmentación), equivalencia entre ambientes (Factor X), diferencias encontradas y análisis de aislamiento para una tienda pequeña.
