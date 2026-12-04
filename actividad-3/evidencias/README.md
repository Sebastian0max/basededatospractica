# Evidencias - Actividad 3

Evidencias generadas ejecutando `actividad-3.sql` en MariaDB 11.8 (compatible con MySQL 8.0+).
La base se recrea desde cero al inicio del script (`DROP DATABASE IF EXISTS geografia`).

| Archivo | Qué demuestra |
|--------|---------------|
| 00-ejecucion-completa.txt | El script completo (C1-C9 + P1-P8) corre de punta a punta con rc=0 y sin errores. |
| 01-verificacion-C1-C9.txt | Estado de las tablas después de C9: columnas nuevas, poblaciones aplicadas por C7, zona de pruebas con sus 2 ciudades y comprobación de que `observaciones` se creó y se eliminó. |
| 02-P5-P8.txt | Resultados de las consultas P5-P8: ciudad de menor superficie, departamentos con menos del 50% de ciudades con población, borrado de la zona (quedan 0) y 33 divisiones de Colombia. |

## Cómo reproducir

```bash
mysql -u root -p < actividad-3.sql
```

O en línea de comandos desde la carpeta `actividad-3/`:

```bash
mariadb -u root -p < actividad-3.sql
```

Ningún dato está inventado: todo lo que ves en los archivos `.txt` es la salida real de MySQL/MariaDB al ejecutar el script.
