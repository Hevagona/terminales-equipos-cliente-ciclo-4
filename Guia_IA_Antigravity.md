# Terminar el kit con un agente de IA — Guía de prompts para Antigravity

**Módulo 099 · Terminales / Equipos Clientes · Sesión 11 · Martes 24 de noviembre de 2026**

Esta guía te lleva, prompt por prompt, desde donde esté tu fork hasta la **entrega final del jueves 3 de diciembre**. El agente escribe y explica. **Tú decides, pruebas y respondes por lo que se sube.**

---

## La idea en una frase

> **La IA escribe rápido. El Codespace nuevo es el juez.**

Todo lo que haga el agente se prueba en un **Codespace nuevo**, como en todo el semestre. Si no corre ahí, no está hecho, aunque el agente diga que sí.

Y una regla que ya conoces: **lo que no está en el repositorio, no existe.** Lo que el agente te explique en el chat se pierde cuando cierras la ventana. Lo que queda en tu fork (el playbook, el README, `PROVISION.md`) es lo que reconstruye el servidor.

---

## Antes de empezar (15 min)

**1. Instala Antigravity.** Entra a [antigravity.google](https://antigravity.google), descarga la versión para tu sistema e instálala. Necesitas iniciar sesión con una cuenta de Google.

**2. Abre tu fork.** En Antigravity, clona tu repositorio (la URL de tu fork en GitHub: botón **Code** → la dirección que termina en `.git`). Si te pide iniciar sesión en GitHub, hazlo.

**3. Configura al agente para que te pida permiso.** En la configuración del agente (los nombres de las opciones cambian entre versiones; busca las que hacen esto):
- **Que te muestre el plan antes de cambiar archivos** y espere tu aprobación (modo de planeación, o revisión del plan).
- **Que te pida permiso antes de ejecutar cualquier comando en la terminal.** Nunca lo dejes ejecutando solo.

**4. Ten abierto, en el navegador, un Codespace de tu fork.** Ahí vas a probar. Antigravity trabaja en tu computador; **Ansible no corre en Windows**, así que las pruebas son siempre en el Codespace.

**El ciclo de trabajo, en cada paso:**

```
Antigravity (escribe y explica)  →  tú revisas el cambio  →  commit y push
          →  Codespace: git pull  →  pruebas  →  ¿salió lo esperado?  →  siguiente prompt
```

---

## Cinco reglas (no se negocian)

1. **Nunca pegues una clave en el chat**, ni la tuya ni una de ejemplo parecida a una real. El agente no necesita la clave: necesita saber **dónde se busca** (`REGISTRO_CLAVE` en el entorno).
2. **No aceptes un cambio que no entiendes.** Pregúntale "¿qué hace esta línea?" las veces que haga falta. Es gratis.
3. **Las versiones se verifican.** Si el agente pone una versión de algo (`ansible-core==...`, `Flask==...`), compruébalo en el Codespace. Las IA a veces inventan versiones y hasta paquetes que no existen.
4. **La evidencia es tuya.** Las salidas de los comandos (`changed=0`, `Permission denied`, el conteo de clientes) las copias **del Codespace**. Nunca le pidas al agente que "llene" los resultados: eso es inventar evidencia.
5. **Se declara.** Al final, en `PROVISION.md`, una sección dice qué hizo la IA y qué verificaste tú (prompt 8).

---

## Prompt 0 — Las reglas del juego

Cópialo tal cual al empezar la conversación:

```
Vas a ayudarme a terminar un proyecto de clase. Contexto:

- Este repositorio es un "kit de despliegue reproducible" para una app web pequeña
  en Flask llamada Registro de Visitas (app.py, crear_db.py, requirements.txt).
- El objetivo es que cualquier persona pueda reconstruir el servidor desde cero,
  sin preguntarme nada, leyendo solo el README.
- La infraestructura se describe con Ansible (provisionar.yml para el ambiente de
  pruebas, produccion.yml para producción, en el mismo servidor).
- Los playbooks se ejecutan en un GitHub Codespace (Ubuntu 24), no en este computador.

Reglas para trabajar conmigo:
1. Antes de cambiar cualquier archivo, explícame en español sencillo qué vas a hacer
   y por qué. Soy estudiante: explica los conceptos, no solo el código.
2. Después de cada cambio, dime exactamente cómo probarlo en un Codespace nuevo:
   qué comandos corro y qué debo ver si quedó bien.
3. Nunca escribas claves, contraseñas ni valores secretos en ningún archivo.
   La clave de la app se lee del entorno (variable REGISTRO_CLAVE).
4. Usa versiones fijadas (==) y no inventes versiones: si no estás seguro de que
   una versión existe, dímelo.
5. No ejecutes comandos con sudo en este computador ni hagas git push sin preguntarme.
6. Ve paso a paso: un cambio a la vez.

Primero, confírmame que entendiste y no cambies nada todavía.
```

**Qué deberías ver:** el agente resume las reglas y no toca nada. Si empieza a cambiar archivos, detenlo y repítele la regla 6.

---

## Prompt 1 — ¿Dónde estoy?

```
Lee todo el repositorio, incluido el historial de git (git log), y hazme un
diagnóstico frente a esta lista de entrega. Para cada punto dime: "listo",
"a medias" o "falta", y por qué. No cambies nada.

1. provisionar.yml: monta el servidor de pruebas (usuario registro, /opt/registro,
   ambiente virtual con las dependencias, base de datos, registro.env con la clave
   tomada del entorno, en modo 0600 y con no_log). Idempotente.
2. produccion.yml: producción en el mismo servidor, segmentada (usuario
   registro-prod, carpeta /opt/registro-prod en 0750, su propia clave
   REGISTRO_CLAVE_PROD distinta de la de pruebas, sin datos de prueba). Idempotente.
3. requirements-infra.txt con Ansible fijado.
4. inspeccionar.sh que no muestra la clave.
5. README que explica a otra persona cómo poner su clave, instalar Ansible,
   montar pruebas y producción, y arrancar las dos apps.
6. PROVISION.md con: verificación de idempotencia, tabla de alcance (qué doy por
   hecho del ambiente), tratamiento de datos sensibles.
7. VERIFICACION_AMBIENTES.md con: intento controlado de acceso antes y después de
   segmentar, equivalencia entre pruebas y producción, una diferencia no prevista
   y la decisión sobre el aislamiento (cuánto puede pagar una tienda pequeña).
8. Que no haya ninguna clave real en la versión actual del repositorio.

Al final, ordena lo que falta del más importante al menos importante.
```

**Qué hacer con la respuesta:** guárdala. Es tu lista de trabajo. **Compruébala:** si dice que algo está "listo", ábrelo y míralo tú. Los agentes a veces dicen que algo existe porque esperan que exista.

---

## Prompt 2 — El servidor de pruebas

**Si ya tienes un `provisionar.yml` que funciona**, salta al 2B.

### 2A — Si no tienes playbook (o no arranca la app)

Primero baja el de referencia del profesor, **en el Codespace**:

```
curl -fsSO https://raw.githubusercontent.com/DacVar/terminales-equipos-cliente-ciclo-4/main/provisionar.yml
curl -fsSO https://raw.githubusercontent.com/DacVar/terminales-equipos-cliente-ciclo-4/main/requirements-infra.txt
curl -fsSO https://raw.githubusercontent.com/DacVar/terminales-equipos-cliente-ciclo-4/main/inspeccionar.sh
ls requirements.txt || curl -fsSO https://raw.githubusercontent.com/DacVar/terminales-equipos-cliente-ciclo-4/main/requirements.txt
git add -A && git commit -m "Playbook de referencia del docente como punto de partida" && git push
```

Luego, en Antigravity, trae ese cambio (*Pull* en el control de versiones) y pídele:

```
Acabo de traer provisionar.yml del repositorio de referencia del profesor.
Explícamelo tarea por tarea: qué estado deja cada una en el servidor, y por qué
la segunda corrida no cambia nada (idempotencia). Explica en especial:
- de dónde sale la clave (lookup) y qué pasa si no está (assert),
- por qué registro.env tiene mode 0600 y no_log,
- cómo se evita que la visita de verificación se repita (register y when).
No cambies nada.
```

**Tú:** escribe en `PROVISION.md`, **con tus palabras**, un párrafo por cada tarea que entendiste. Y arriba, una línea: *"el playbook de pruebas parte del de referencia del docente, bajado el 24-nov"*.

### 2B — Si ya tienes tu playbook

```
Revisa mi provisionar.yml frente al punto 1 de la lista. Propón los cambios que
falten, uno por uno, explicando cada uno. En particular: que la clave salga del
entorno con lookup('ansible.builtin.env', 'REGISTRO_CLAVE'), un assert que detenga
el playbook si falta, y registro.env en 0600 con no_log.
```

### Cómo probarlo (en un Codespace nuevo, con tu secreto `REGISTRO_CLAVE` creado)

```
echo ${REGISTRO_CLAVE:+definida}
pip install -r requirements-infra.txt
export PATH="$HOME/.local/bin:$PATH"
ansible-playbook provisionar.yml
ansible-playbook provisionar.yml
env -u REGISTRO_CLAVE ansible-playbook provisionar.yml
cat /opt/registro/registro.env
```

**Debes ver:** `definida`; la segunda corrida con **`changed=0`**; la tercera **se detiene** en el `assert` con su mensaje; y el `cat` dice **`Permission denied`**. Pega los `PLAY RECAP` en `PROVISION.md`.

**La app arriba:**

```
sudo -u registro bash -c 'set -a; . /opt/registro/registro.env; set +a; cd /opt/registro; exec venv/bin/python app.py'
```

PORTS → 5000 → *Open in Browser*. Registra una visita: **la hora tiene que ser la de Colombia.**

---

## Prompt 3 — Producción, segmentada

```
Ahora necesito producción en el mismo servidor. Crea produccion.yml a partir de
provisionar.yml, con estas diferencias, y explícame cada una y qué riesgo evita:
- usuario de sistema propio: registro-prod, dueño de todo /opt/registro-prod,
- la carpeta /opt/registro-prod con mode 0750 y registro.env con 0600 y no_log,
- la clave sale de REGISTRO_CLAVE_PROD, y un assert comprueba que existe y que
  NO es igual a REGISTRO_CLAVE,
- sin la visita de verificación: producción no lleva datos de prueba.
Tiene que ser idempotente. No toques provisionar.yml.
```

**Revisa antes de aceptar:** busca en el archivo las cuatro diferencias. Si falta una, díselo.

### Cómo probarlo (Codespace con los dos secretos, `REGISTRO_CLAVE` y `REGISTRO_CLAVE_PROD`, distintos)

```
git pull
ansible-playbook produccion.yml
ansible-playbook produccion.yml
REGISTRO_CLAVE_PROD="$REGISTRO_CLAVE" ansible-playbook produccion.yml
```

**Debes ver:** la segunda corrida con **`changed=0`**, y la tercera **se detiene** porque la clave es la misma de pruebas.

---

## Prompt 4 — El intento controlado de acceso

```
Necesito comprobar el aislamiento intentando entrar, no solo describiéndolo.
Dame los comandos para, desde el usuario de pruebas (registro), intentar:
1) leer la clave de producción, sin imprimirla en pantalla,
2) ver los nombres de las visitas de producción,
3) borrar las visitas de producción,
y un cuarto comando, como administrador, que cuente las visitas de producción.
Explícame qué debería salir en cada uno si la segmentación funciona.
No los ejecutes tú: los corro yo en el Codespace.
```

**Compara** lo que te dé con estos (son los de la clase):

```
sudo sqlite3 /opt/registro-prod/registro.db "INSERT INTO visitas (nombre, momento) VALUES ('Marta Gómez','2026-11-24 08:12'), ('Luis Herrera','2026-11-24 09:40'), ('Ana Ríos','2026-11-24 10:05');"
sudo -u registro test -r /opt/registro-prod/registro.env && echo "SÍ: pruebas puede leer la clave de producción" || echo "NO: acceso denegado"
sudo -u registro sqlite3 /opt/registro-prod/registro.db "SELECT nombre FROM visitas;"
sudo -u registro sqlite3 /opt/registro-prod/registro.db "DELETE FROM visitas;"
sudo sqlite3 /opt/registro-prod/registro.db "SELECT COUNT(*) FROM visitas;"
```

**Debes ver:** `NO: acceso denegado`, dos errores de `sqlite3` (`unable to open database file`) y el conteo en **3**. **Copia la salida real** a `VERIFICACION_AMBIENTES.md`. Esa salida es la evidencia que pide el syllabus.

*(Opcional, para ver el problema: borra producción con `sudo rm -rf /opt/registro-prod`, haz una copia "con prisa" con `sed 's#/opt/registro#/opt/registro-prod#g' provisionar.yml > produccion_con_prisa.yml`, móntala, ponle los clientes y repite los intentos. Anota qué pasó en la sección "Antes de segmentar". Después vuelve a correr `produccion.yml`.)*

---

## Prompt 5 — ¿Pruebas y producción son iguales en lo que importa?

```
Dame comandos para comprobar, en el servidor, que pruebas y producción tienen:
las mismas dependencias de Python (pip freeze de cada venv), la misma versión de
Python, el mismo esquema de base de datos y la misma zona horaria. Usa diff
cuando se pueda. Explícame por qué importa que sean iguales (factor X de
The Twelve-Factor App) y qué cosas SÍ deben ser distintas entre los dos.
```

**Corre los comandos en el Codespace** y copia la salida a `VERIFICACION_AMBIENTES.md`. Si algo sale distinto, **no lo arregles todavía**: es tu **diferencia no prevista**. Pregúntale al agente:

```
En la equivalencia me salió esta diferencia: (pega la salida).
¿Una prueba que pasa en pruebas deja de decirme algo sobre producción por esto?
Dame argumentos para corregirla y argumentos para aceptarla. No decidas por mí.
```

**Tú decides** y lo escribes: qué es, si la corriges o la aceptas, y por qué.

---

## Prompt 6 — El README, para alguien que no eres tú

```
Escribe en el README una sección "Cómo reconstruir los dos ambientes desde cero"
para una persona que nunca ha visto este proyecto y no puede preguntarme nada.
Debe decir, en orden: cómo crear sus propias claves (secreto de Codespaces o
read -s, nunca la mía), cómo instalar Ansible (incluido el export PATH), cómo
montar pruebas y producción, qué debe dar la segunda corrida, cómo arrancar la
app de pruebas (puerto 5000) y la de producción (puerto 5001), y cómo comprobar
el aislamiento. Usa los comandos exactos que ya están en el repositorio.
```

**Después, la prueba de verdad.** Pídele que haga de compañero:

```
Ahora actúa como un compañero que tiene SOLO el README, un Codespace nuevo y
ninguna otra información. Recorre el README paso a paso y dime en qué puntos
tendrías que adivinar algo o preguntarme. No lo corrijas: solo haz la lista.
```

Corrige lo que salga. **Y luego hazlo tú de verdad**: Codespace nuevo, solo el README, al pie de la letra.

---

## Prompt 7 — Ninguna clave en el repositorio

```
Busca en la versión actual del repositorio cualquier clave, contraseña o valor
que parezca secreto (por ejemplo líneas REGISTRO_CLAVE= con un valor real).
Busca también en el historial de git. Dime qué encontraste y dónde, sin mostrarme
los valores completos. Explícame por qué borrarla en un commit nuevo no la saca
del historial, y qué hay que hacer (rotar, revisar, limpiar, declarar).
```

**Compruébalo tú también** en el Codespace: `git grep -n "REGISTRO_CLAVE=" HEAD`. Solo pueden salir ejemplos (`tu_clave`) y la línea con `{{ registro_clave }}`.

Si en tu historial hay una clave vieja: **rótala** (secreto nuevo con otro valor) y decláralo en `PROVISION.md`, sección *Tratamiento de datos sensibles*.

---

## Prompt 8 — Declarar el uso de IA

```
Ayúdame a redactar una sección "Uso de IA" para PROVISION.md con tres partes:
qué le pedí a la IA (en resumen, por archivo), qué cambié o rechacé de lo que
propuso, y qué verifiqué yo en un Codespace nuevo (con qué comandos y qué salió).
Deja espacios marcados con [COMPLETAR] donde solo yo sé la respuesta.
```

**Completa tú los `[COMPLETAR]`.** Esta sección no baja la nota. Lo que la baja es que se note que la IA hizo algo que nadie verificó.

---

## Si algo falla

| Lo que pasa | Qué hacer |
|---|---|
| El agente cambia varios archivos de una vez | Detenlo. "Un cambio a la vez, y explícame antes." |
| El agente quiere ejecutar `ansible-playbook` en tu computador | Rechaza. "Eso se corre en el Codespace; dame el comando y lo corro yo." |
| El agente te pide la clave | **No se la des.** "La clave se lee de REGISTRO_CLAVE en el entorno; no la necesitas." |
| El playbook que escribió da error en el Codespace | Pégale el error completo (sin claves) y pídele que te explique **qué significa** antes de que lo arregle. |
| `ansible: command not found` | `export PATH="$HOME/.local/bin:$PATH"`. Y que el README lo diga. |
| La segunda corrida no da `changed=0` | Pregúntale qué tarea salió en amarillo y por qué. Es idempotencia: la tarea está escrita como paso, no como estado. |
| Se te acabó el uso gratis del agente | Sigue con esta guía a mano: cada prompt dice qué tiene que quedar y cómo probarlo. |
| No sabes si lo que dice el agente es cierto | Pruébalo en el Codespace. Si no se puede probar, pregúntale de dónde sale. |

---

## Lista de entrega final — jueves 3 de diciembre, 11:59 pm

En tu fork, con push:

- [ ] `provisionar.yml` y `produccion.yml`, con `changed=0` en la segunda corrida (anotado).
- [ ] `requirements-infra.txt` con Ansible fijado.
- [ ] `inspeccionar.sh` que no muestra la clave.
- [ ] `README.md` con el que otra persona reconstruye **los dos** ambientes sin preguntarte.
- [ ] `PROVISION.md`: punto de partida, idempotencia, tabla de alcance, datos sensibles, **uso de IA**.
- [ ] `VERIFICACION_AMBIENTES.md`: intento de acceso (con la salida real), equivalencia, una diferencia no prevista con tu decisión, y tu decisión sobre cuánto aislamiento puede pagar la tienda.
- [ ] `git grep -n "REGISTRO_CLAVE=" HEAD` sin claves reales.

**Las dos condiciones para aprobar:** el ambiente se reconstruye desde cero con tu descripción, **sin pasos a mano que no estén escritos**, y el repositorio **no tiene credenciales**.
