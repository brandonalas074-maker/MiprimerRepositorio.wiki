EJERCICIO 1:

etiqueta = input("Ingrese la etiqueta de rastreo: ")

# Validación de seguridad
if etiqueta == "" or etiqueta is None:
    print("Error: entrada vacía")
else:
    # Extraer categoría usando slicing, en mi caso split
    partes = etiqueta.split("-")
    categoria = partes[1]

    print(f"Categoría: {categoria}")

    # Aplicamos el operador ternario
    ruta = "Ruta Local" if etiqueta.endswith("SV") else "Ruta Internacional"

    print(ruta)

Bueno pues el código básicamente ya esta con sus intrucciones, y entonces solo las segui, a excepción de que use Split en vez de Slicing, debido a que el formato venia separado por guiones, entonces: split("-") divide el texto en partes más fáciles de manipular. f" categoría: sirve para meter variables dentro de un texto sin tener que concatenar y significa formatted string. Y,  por qué tampoco no use muchos if, es debido a que el operador ternario hace el código más compacto. Y ya lo demás, el código cumple con lo que se pedía, solo hice el código de una manera más resumida.
