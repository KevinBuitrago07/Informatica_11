# Informatica_11
💻 Espacio donde se almacenan tareas, proyectos y prácticas realizadas en el grado 11 como parte del proceso académico.
# Programa FizzBuzz del 1 al 100
for numero in range(1, 101):
    # Primero revisamos si es divisible por ambos (3 y 5)
    if numero % 3 == 0 and numero % 5 == 0:
        print("fizzbuzz")
    # Luego revisamos si es divisible solo por 3
    elif numero % 3 == 0:
        print("fizz")
    # Luego revisamos si es divisible solo por 5
    elif numero % 5 == 0:
        print("buzz")
    # Si no cumple ninguna, imprimimos el número
    else:
        print(numero)
