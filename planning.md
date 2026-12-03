# Plan de Trabajo — Finalización del Kit de Despliegue Reproducible

**Proyecto:** Registro de Visitas (Flask + Ansible)  
**Entrega final:** Jueves 3 de diciembre, 11:59 pm  
**Regla de oro:** *La IA escribe y explica. El Codespace nuevo es el juez.*

---

## 1. Contexto y Objetivos

El objetivo de este proyecto es construir un **kit de despliegue reproducible** para una aplicación web pequeña en Flask. Cualquier persona debe poder clonar el repositorio en un GitHub Codespace nuevo (Ubuntu 24), seguir únicamente las instrucciones del `README.md` y levantar:
1. **Ambiente de Pruebas:** Bajo el usuario del sistema `registro`, en `/opt/registro`, con su clave `REGISTRO_CLAVE`, virtualenv y base de datos de pruebas con visita de verificación.
2. **Ambiente de Producción:** En la misma máquina pero completamente segmentado y aislado, bajo el usuario `registro-prod`, en `/opt/registro-prod`, con permisos restrictivos (`0750` y `0600`), su clave independiente `REGISTRO_CLAVE_PROD` y sin datos de prueba.

---

## 2. Arquitectura y Uso de Ansible

Ansible es la herramienta central de automatización de este proyecto. Su función es garantizar que cualquier servidor pueda ser aprovisionado de forma **reproducible** y **declarativa**:
- **Declarativo vs Imperativo:** En lugar de ejecutar una lista de pasos (`bash provisionar.sh`), Ansible describe el **estado final deseado** del sistema (p. ej. "el usuario debe existir", "el archivo debe tener permisos 0600"). Si ya está en ese estado, no hace nada.
- **Idempotencia (`changed=0`):** Una corrida sobre un sistema ya configurado debe dar `ok` en todas las tareas y `changed=0`. Esto asegura que correr el playbook múltiples veces sea completamente seguro.
- **Módulos nativos (`ansible.builtin.*`):**
  - `ansible.builtin.assert`: Detiene la ejecución si falta una variable obligatoria.
  - `ansible.builtin.user` / `group`: Administra usuarios y grupos del sistema sin shell de login (`/usr/sbin/nologin`).
  - `ansible.builtin.file`: Crea carpetas y asegura permisos (`0750`).
  - `ansible.builtin.copy`: Despliega archivos de código y configuración sensible (`0600`).
  - `ansible.builtin.pip`: Gestiona el entorno virtual de Python (`venv`) y sus dependencias.
  - `ansible.builtin.command`: Ejecuta scripts de inicialización (`crear_db.py`).
- **Seguridad en Ansible:**
  - `lookup('ansible.builtin.env', 'REGISTRO_CLAVE')`: Extrae el secreto de la memoria del entorno en tiempo de ejecución.
  - `no_log: true`: Evita que Ansible imprima en consola o logs el contenido de tareas que manipulan secretos.
- **Comandos de ejecución en el Codespace:**
  - Instalar: `pip install -r requirements-infra.txt` y `export PATH="$HOME/.local/bin:$PATH"`
  - Pruebas: `ansible-playbook provisionar.yml`
  - Producción: `ansible-playbook produccion.yml`

---

## 3. Reglas de Trabajo No Negociables

1. **Explicar antes de cambiar:** En español sencillo, conceptos antes del código.
2. **Un solo cambio a la vez:** Paso a paso, sin tocar múltiples archivos no relacionados.
3. **Cero secretos en el código:** Nunca escribir claves reales en archivos ni pegarlas en el chat. Se toman del entorno (`REGISTRO_CLAVE` y `REGISTRO_CLAVE_PROD`).
4. **Versiones fijadas (`==`):** Nada de versiones flotantes o inventadas.
5. **No sudo local ni git push automático:** Todo se prueba en el Codespace. En este computador no se ejecuta `sudo` ni se hace `git push` sin permiso explícito.
6. **La evidencia es tuya:** Las salidas de terminal (`changed=0`, `Permission denied`, conteos) se obtienen de corridas reales en el Codespace; no se inventan.

---

## 3. Ciclo de Trabajo por Cada Paso

```text
Antigravity (explica y edita) 
       ↓ 
Tú revisas la explicación y el cambio
       ↓ 
git add, commit y push hacia GitHub
       ↓ 
En Codespace nuevo: git pull (o git clone)
       ↓ 
Ejecutas los comandos de prueba indicados
       ↓ 
¿Salió el resultado esperado?
    ├── SÍ → Marcar paso en planning.md y pasar al siguiente
    └── NO → Traer el error exacto (sin claves) al chat para analizarlo
```

---

## 4. Estado Actual del Repositorio (Diagnóstico)

| Componente | Estado | Detalle |
| :--- | :---: | :--- |
| `requirements-infra.txt` | **Listo** | Fija `ansible-core==2.17.6`. |
| `provisionar.yml` (Pruebas) | **Listo (probado)** | Actualizado con `/usr/bin/python3 -m venv` y sin `become_user`; evidencias en `PROVISION.md`. |
| `produccion.yml` (Producción) | **Listo (probado)** | Probado en Codespace (`changed=0` y validación de claves distintas); evidencia en `PROVISION.md`. |
| `inspeccionar.sh` | **Listo** | Enmascara `REGISTRO_CLAVE` y se limpió el encabezado duplicado. |
| `app.py` | **Listo** | Usa `ZoneInfo("America/Bogota")` para registrar la hora local de Colombia (`a8cce48`). |
| `README.md` | **Listo (en prueba final)** | Guía completa desde cero para pruebas (`5000`) y producción (`5001`); pendiente verificar puertos y corrida limpia en Codespace nuevo. |
| `PROVISION.md` | **En curso (casi listo)** | Secciones 1–3 listas; faltan salida de `git grep` en sección 4 y los 2 `[COMPLETAR]` de Uso de IA (sección 5). |
| `VERIFICACION_AMBIENTES.md` | **Listo** | Pruebas de acceso cruzado, equivalencia (Factor X), correcciones (Python y `ZoneInfo`) y decisión Opción 2 (Docker) completas. |
| Repositorio sin secretos | **Verificado (falta pegar evidencia)** | Sin claves reales en `HEAD` ni en el historial (`5d90af2..a8cce48`); falta pegar salida de `git grep` en `PROVISION.md`. |

---

## 5. Fases de Ejecución Paso a Paso

### Fase 1: Base de Infraestructura (Prompt 2 - Parte 1)
- [x] **Paso 1.1:** Crear `requirements-infra.txt` fijando `ansible-core` con una versión estable verificada (`ansible-core==2.17.6`).
  - *Prueba en Codespace:* `pip install -r requirements-infra.txt` y `ansible --version`.

### Fase 2: Completar Ambiente de Pruebas (Prompt 2 - Parte 2)
- [x] **Paso 2.1:** Extender `provisionar.yml` para copiar la app, crear `venv`, instalar dependencias, inicializar BD e insertar visita inicial idempotente.
- [x] **Paso 2.2:** Probar `provisionar.yml` en un Codespace nuevo y guardar el `PLAY RECAP` (`changed=0`) para `PROVISION.md`.

### Fase 3: Ambiente de Producción Segmentado (Prompt 3)
- [x] **Paso 3.1:** Crear `produccion.yml` con usuario `registro-prod`, carpeta `/opt/registro-prod` (`0750`), `registro.env` (`0600`, `no_log`), `REGISTRO_CLAVE_PROD` distinta a `REGISTRO_CLAVE` y sin datos de prueba.
- [x] **Paso 3.2:** Probar `produccion.yml` en el Codespace (`changed=0` y validación de claves iguales) y pegar el `PLAY RECAP` en `PROVISION.md`.

### Fase 4: Pruebas de Seguridad y Factor X (Prompts 4 y 5)
- [x] **Paso 4.1 (Preparación):** Crear plantilla de `VERIFICACION_AMBIENTES.md` con comandos de intento controlado de acceso y equivalencia.
- [x] **Paso 4.2 (Ejecución en Codespace):** Correr el intento controlado de acceso y los comandos `diff` de equivalencia en el Codespace, pegar las salidas reales en `VERIFICACION_AMBIENTES.md` y redactar las decisiones en los espacios `[COMPLETAR]`.

### Fase 5: Documentación de Aprovisionamiento (Prompts 2 y 8)
- [x] **Paso 5.1 (Borrador):** Crear `PROVISION.md` con explicación de tareas, tabla de alcance, datos sensibles y estructura de "Uso de IA".
- [ ] **Paso 5.2 (Completar evidencia):** Pegar en `PROVISION.md` las salidas reales del Codespace y completar los `[COMPLETAR]` de la sección "Uso de IA".

### Fase 6: Manual de Reconstrucción y Auditoría Final (Prompts 6 y 7)
- [x] **Paso 6.1:** Redactar `README.md` completo desde cero y limpiar `inspeccionar.sh`.
- [ ] **Paso 6.2:** Prueba real en un Codespace nuevo siguiendo **únicamente** el `README.md` paso a paso, más verificación final con `git grep -n "REGISTRO_CLAVE=" HEAD`.
