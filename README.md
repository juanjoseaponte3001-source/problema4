
# FASE 5 - EVALUACIÓN FINAL POA
# Problema 4 - Videoteca Digital
# Título, Año, Calificación, Género
videoteca = [
    ["Inception", 2010, 9.0, "Ciencia Ficción"],
    ["Interstellar", 2014, 8.8, "Ciencia Ficción"],
    ["The Batman", 2022, 8.1, "Acción"],
    ["Avatar 2", 2022, 7.8, "Aventura"],
    ["Dune", 2021, 8.3, "Ciencia Ficción"],
    ["Joker", 2019, 8.5, "Drama"],
    ["Top Gun Maverick", 2022, 8.4, "Acción"]
]
def contar_titulos(lista, calificacion_minima, anio_limite):

    contador = 0

    for titulo in lista:

        nombre = titulo[0]
        anio = titulo[1]
        calificacion = titulo[2]

        if calificacion >= calificacion_minima and anio >= anio_limite:
            contador += 1

    return contador
print("=== VIDEOTECA DIGITAL ===")
calificacion_usuario = float(input("Ingrese la calificación mínima: "))
anio_usuario = int(input("Ingrese el año límite: "))
resultado = contar_titulos(
    videoteca,
    calificacion_usuario,
    anio_usuario
)
print("\nCantidad de títulos que cumplen los criterios:", resultado)
