## Verificación de idempotencia – clave desde el secreto (taller del 17-nov)
- 1.ª corrida: changed=__ failed=__
- 2.ª corrida: changed=__ failed=__
- Sin la clave (env -u): se detuvo en la tarea "____"
- cat de registro.env sin sudo: ____
- Rotación con read -s: changed=__
## Verificación

### 1ª corrida
PLAY RECAP
localhost                  : ok=13   changed=1    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0
  
### Prueba negativa sin clave
PLAY RECAP
localhost                  : ok=2    changed=0    unreachable=0    failed=1    skipped=0    rescued=0    ignored=0   