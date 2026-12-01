# Verificación de Ambientes y Segmentación (`VERIFICACION_AMBIENTES.md`)

Este documento reúne la evidencia práctica de aislamiento entre el ambiente de pruebas (`/opt/registro`) y el de producción (`/opt/registro-prod`) en el mismo servidor, así como la verificación de equivalencia entre ambos y la decisión técnica/económica sobre el nivel de aislamiento.

---

## 1. Intento controlado de acceso (Antes y después de segmentar)

### Antes de segmentar (escenario de riesgo)
Si por rapidez se hubiera copiado la app de pruebas en otra carpeta manteniendo el mismo usuario (`registro`) o permisos abiertos (`0755` / `0644`), cualquier proceso o error ejecutado en pruebas tendría permiso en el sistema operativo para:
- Leer la clave secreta de producción (`registro.env`).
- Consultar los nombres reales de los visitantes en la base de datos de producción (`SELECT`).
- Modificar o borrar registros reales de clientes (`DELETE`).

*(Opcional: si probaste el escenario "con prisa" usando `produccion_con_prisa.yml`, pega aquí lo que ocurrió).*
```text
[COMPLETAR (opcional): resultado si probaste antes de segmentar]
```

### Después de segmentar (evidencia real en el Codespace)

Con `produccion.yml` aplicado, producción pertenece al usuario `registro-prod` con carpeta `0750` y configuración `0600`. Se insertaron 3 visitantes ficticios en producción como administrador y luego se intentó acceder actuando **como el usuario de pruebas (`registro`)**:

```bash
sudo sqlite3 /opt/registro-prod/registro.db "INSERT INTO visitas (nombre, momento) VALUES ('Marta Gómez','2026-11-24 08:12'), ('Luis Herrera','2026-11-24 09:40'), ('Ana Ríos','2026-11-24 10:05');"
sudo -u registro test -r /opt/registro-prod/registro.env && echo "SÍ: pruebas puede leer la clave de producción" || echo "NO: acceso denegado"
sudo -u registro sqlite3 /opt/registro-prod/registro.db "SELECT nombre FROM visitas;"
sudo -u registro sqlite3 /opt/registro-prod/registro.db "DELETE FROM visitas;"
sudo sqlite3 /opt/registro-prod/registro.db "SELECT COUNT(*) FROM visitas;"
```

**Salida real obtenida en el Codespace:**
```text
[COMPLETAR: pega aquí la salida exacta de los comandos anteriores desde el Codespace.
Debe verse: NO: acceso denegado, dos errores unable to open database file, y el conteo final en 3]
```

**Conclusión de seguridad:** La segmentación por usuarios del sistema y permisos (`0750` / `0600`) bloqueó tanto la lectura del secreto como cualquier consulta o borrado de datos en producción desde el usuario de pruebas.

---

## 2. Equivalencia entre pruebas y producción (Factor X de *The Twelve-Factor App*)

El **Factor X (Paridad desarrollo/producción)** propone que los ambientes de pruebas y producción sean tan parecidos como sea posible para evitar el clásico *"en pruebas sí funcionaba y en producción se dañó"*.

* **Qué debe ser igual:** sistema operativo, versión de Python, librerías exactas (`pip freeze`), esquema de la base de datos y zona horaria (`TZ=America/Bogota`).
* **Qué SÍ debe ser distinto:** identidad de ejecución (usuario `registro` vs `registro-prod`), carpeta y base de datos (`/opt/registro` vs `/opt/registro-prod`), clave secreta (`REGISTRO_CLAVE` vs `REGISTRO_CLAVE_PROD`), puerto de escucha (`5000` vs `5001`) y los datos (visita de prueba vs datos reales).

### Comandos de comprobación ejecutados en el Codespace

```bash
echo "== 1. Dependencias Python (pip freeze) =="
diff <(sudo -u registro /opt/registro/venv/bin/pip freeze) <(sudo -u registro-prod /opt/registro-prod/venv/bin/pip freeze) && echo "IGUALES"

echo "== 2. Versión de Python =="
diff <(/opt/registro/venv/bin/python --version) <(/opt/registro-prod/venv/bin/python --version) && echo "IGUALES"

echo "== 3. Esquema de la base de datos =="
diff <(sudo sqlite3 /opt/registro/registro.db ".schema") <(sudo sqlite3 /opt/registro-prod/registro.db ".schema") && echo "IGUALES"

echo "== 4. Zona horaria =="
diff <(sudo grep '^TZ=' /opt/registro/registro.env) <(sudo grep '^TZ=' /opt/registro-prod/registro.env) && echo "IGUALES"
```

**Salida real obtenida en el Codespace:**
```text
[COMPLETAR: pega aquí la salida exacta de los 4 comandos anteriores]
```

---

## 3. Diferencia no prevista y decisión

*(Si al correr los comandos de equivalencia —o al comparar cómo operan pruebas y producción— encontraste alguna diferencia no prevista, documéntala aquí. Por ejemplo: diferencias en el modo de arranque `python app.py` con `debug=True` en puerto 5000 frente a `flask run --port 5001` sin `debug=True` en producción, o la cantidad/contenido de registros iniciales o alguna salida distinta de `diff`).*

* **Diferencia observada:**
  `[COMPLETAR: describe exactamente qué salió distinto]`
* **¿Afecta la validez de las pruebas frente a producción?:**
  `[COMPLETAR: analiza si una prueba que pasa en pruebas deja o no de ser confiable para producción por esta diferencia]`
* **Decisión (corregirla o aceptarla) y por qué:**
  `[COMPLETAR: indica tu decisión y la justificación]`

---

## 4. Decisión sobre el aislamiento: ¿cuánto puede pagar una tienda pequeña?

Para una tienda pequeña (por ejemplo, un negocio local con pocos registros diarios y presupuesto limitado), existen distintos niveles de aislamiento con costos y riesgos diferentes:

| Opción de aislamiento | Costo aproximado | Qué protege | Qué riesgo permanece |
| :--- | :--- | :--- | :--- |
| **1. Un mismo servidor con usuarios y permisos separados** (modelo de este proyecto: `registro` vs `registro-prod`) | **Bajo** (un solo VPS o máquina; costo base único) | Impide acceso cruzado entre archivos, claves y bases SQLite mediante el sistema operativo Linux. | Comparten la misma CPU, memoria RAM, disco y kernel; si un ambiente satura la máquina o alguien obtiene acceso `root`, afecta a ambos. |
| **2. Contenedores separados (Docker) en el mismo servidor** | **Bajo / Medio** (mismo servidor, más tiempo de configuración y mantenimiento) | Aísla procesos, redes internas y dependencias del sistema de forma más limpia. | Siguen compartiendo el mismo servidor físico/VPS y el mismo kernel. |
| **3. Servidores o máquinas virtuales separados** (uno para pruebas, uno para producción) | **Doble o mayor** (pagar dos instancias/VPS más copias de respaldo independientes) | Aislamiento total de recursos (CPU, disco, red, fallos del sistema operativo). | Mayor costo mensual y mayor esfuerzo de administración para un negocio pequeño. |

**Mi decisión para la tienda pequeña:**
`[COMPLETAR: escribe aquí qué nivel de aislamiento recomiendas para la tienda pequeña (por ejemplo, empezar con un solo servidor segmentado por usuarios y respaldos periódicos, o separar máquinas si crece el negocio) y por qué ese equilibrio entre costo y riesgo es razonable]`
