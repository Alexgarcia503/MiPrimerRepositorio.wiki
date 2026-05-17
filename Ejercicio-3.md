# =========================
# EJERCICIO 3
# =========================

temperaturas.append(temp)

# Explicación:
# Cada lectura ingresada por el usuario se almacena
# dentro de la lista de temperaturas.


match temperatura:

# Explicación:
# La estructura match-case permite evaluar distintos escenarios
# específicos según el valor de la temperatura.


case 0:

# Explicación:
# Detecta el punto exacto de congelación y genera
# una alerta específica del sistema.


estado = "Estado: Estable" if 10 <= temperatura <= 30 else "Estado: Crítico"

# Explicación:
# El operador ternario clasifica automáticamente la temperatura
# según el rango considerado seguro por el sistema.