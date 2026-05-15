nombre_completo = input("Ingrese su nombre completo: ")

# Convertimos a lista
lista_nombres = nombre_completo.split()

# Invertimos la lista
lista_invertida = lista_nombres[::-1]

# Ussamos For anidado
for palabra in lista_invertida:

    for letra in palabra:
        print(letra, end=".")

    print(" ", end="")
--------------------------------------------------------------------------
El programa básicamente lo que hace, es invertir los nombres, y separa letras por medio de puntos.

¿Por qué usé [::-1]?: Porque es slicing negativo para invertir listas.

¿Por qué usé for anidado?
    Debido a que: El primer for recorre palabras, el segundo for recorre letras.

¿Por qué usé end="."?
    Para imprimir letras en la misma línea separadas por puntos.

Eso es todo, son cosas que no tenía muy en claro, pero ya quedamos jeje.