def registrar_sesiones():
    matriz_sesiones = []

    while True:
        try:
            cantidad = int(input("Ingrese la cantidad de sesiones a registrar (mínimo 5): "))
            if cantidad >= 5:
                break
            else:
                print("Error: Debe ingresar al menos 5 sesiones.")
        except ValueError:
            print("Error: Por favor, ingrese un número entero válido.")

    for i in range(cantidad):
        print(f"\n--- Datos de la sesión {i + 1} ---")
        
        id_cliente = input("ID del Cliente: ").strip()
        while not id_cliente:
            print("Error: El ID del cliente no puede quedar vacío.")
            id_cliente = input("ID del Cliente: ").strip()

        while True:
            try:
                duracion = int(input("Duración de la sesión (en segundos): "))
                if duracion >= 0:
                    break
                else:
                    print("Error: La duración debe ser mayor o igual a 0.")
            except ValueError:
                print("Error: Ingrese un número entero válido para la duración.")

        while True:
            try:
                clics = int(input("Número de clics: "))
                if clics >= 0:
                    break
                else:
                    print("Error: El número de clics debe ser mayor o igual a 0.")
            except ValueError:
                print("Error: Ingrese un número entero válido para los clics.")

        matriz_sesiones.append([id_cliente, duracion, clics])

    return matriz_sesiones

def clasificar_compromiso(duracion, clics):
    if duracion > 180 and clics > 8:
        return "Alto"
    elif duracion < 60 or clics < 3:
        return "Bajo"
    else:
        return "Medio"


def generar_informe(matriz_sesiones):
    print("\n==============================================")
    print("      INFORME DE COMPROMISO DE CLIENTES       ")
    print("==============================================")
    print(f"{'ID del Cliente':<18} | {'Clasificación Final':<20}")
    print("-" * 46)

    for sesion in matriz_sesiones:
        id_cliente = sesion[0]
        duracion = sesion[1]
        clics = sesion[2]

        nivel = clasificar_compromiso(duracion, clics)
        print(f"{id_cliente:<18} | {nivel:<20}")


sesiones = registrar_sesiones()
generar_informe(sesiones)
