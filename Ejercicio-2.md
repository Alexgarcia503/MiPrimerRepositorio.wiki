# =========================
# EJERCICIO 2
# =========================

from decimal import Decimal

# Explicación:
# Se importa Decimal para trabajar con precisión bancaria
# y evitar errores de redondeo producidos por float.


total = Decimal("0")

# Explicación:
# El acumulador total inicia como Decimal para mantener
# precisión exacta durante todas las operaciones.


precio = Decimal(entrada)

# Explicación:
# Convierte el valor ingresado por el usuario en un número decimal
# preciso antes de sumarlo al total acumulado.


except ValueError:

# Explicación:
# Captura errores cuando el usuario escribe texto inválido
# en lugar de números y evita que el programa se cierre.
