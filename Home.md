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




