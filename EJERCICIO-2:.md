from decimal import Decimal

total = Decimal("0")

while True:
    try:
        precio = Decimal(
            input("Ingrese el precio del producto (oprime 0 para salir): ")
        )

        if precio == 0:
            break

        total += precio

    except ValueError:
        print("Advertencia: Debe ingresar un número válido")

    except:
        print("Entrada inválida")

print(f"Total acumulado: ${total}")

--------------------------------------------------------------------------------------
El programa hace lo siguiente:

Simula un sistema de cobro que:
-Recibe precios, evita errores, acumula montos, y termina cuando se ingresa 0.
-Por qué usé Decimal y no float? Pues porque el ejercicio pedía precisión bancaria!, (float pude fallar o ser menos preciso)
-Usé while True debido a que:

El número de productos es desconocido.
El usuario puede ingresar muchos precios hasta decidir salir.
Y básicamente eso sería...