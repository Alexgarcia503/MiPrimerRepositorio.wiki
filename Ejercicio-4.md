# =========================
# EJERCICIO 4
# =========================

for numero in range(1, 51):

# Explicación:
# El sistema recorre automáticamente una secuencia
# de 50 registros simulando una auditoría completa.


if numero % 3 == 0:
    continue

# Explicación:
# Los registros múltiplos de 3 son considerados corruptos
# y se omiten utilizando continue.


if numero == 42:
    break

# Explicación:
# Cuando se detecta el registro 42, el sistema interpreta
# una amenaza de seguridad y finaliza inmediatamente la auditoría.
