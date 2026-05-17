# =========================
# EJERCICIO 1
# =========================

primer_guion = etiqueta.find("-")
ultimo_guion = etiqueta.rfind("-")

# Explicación:
# Estas variables localizan la posición del primer y último guion
# dentro del código de rastreo para separar correctamente cada sección.


categoria = etiqueta[primer_guion + 1:ultimo_guion]

# Explicación:
# Se utiliza slicing para extraer únicamente la categoría del paquete,
# eliminando el año y el código del país.


ruta = "Ruta Local" if etiqueta.endswith("SV") else "Ruta Internacional"

# Explicación:
# El operador ternario evalúa si el código termina en “SV”.
# Si coincide, el paquete se clasifica como local; de lo contrario,
# como internacional.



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



# =========================
# EJERCICIO 5
# =========================

partes_nombre = nombre_completo.split()

# Explicación:
# Divide el nombre completo en una lista separando
# cada palabra mediante espacios.


nombre_invertido = partes_nombre[::-1]

# Explicación:
# El slicing negativo invierte el orden de la lista
# para mostrar primero el apellido y luego el nombre.


for letra in palabra:

# Explicación:
# El segundo bucle recorre individualmente cada carácter
# de la palabra para aplicar el formato solicitado.


print(letra, end=".")

# Explicación:
# Muestra cada letra separada por puntos sin generar
# saltos de línea entre caracteres.
