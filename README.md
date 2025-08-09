# Gestor-de-Notas-Acad-micas
El sistema a desarrollar es un Gestor de Notas Académicas para ser utilizado por un estudiante. Este sistema funcionará en consola y permitirá registrar, visualizar, modificar, eliminar, analizar y organizar las calificaciones de los cursos que el estudiante ha cursado. 

Requisitos Funcionales
Guardar la información básica de un nuevo usuario (nombre, edad, correo, etc.).
Mostrar en pantalla la información registrada de los usuarios.
Actualizar los datos de un usuario existente.
Borrar completamente la información de un usuario del sistema.
Mostrar un resumen general de los registros y estadísticas básicas.

Requisitos No Funcionales:
El sistema se desarrollará en Python, funcionando exclusivamente en consola.
Solo se utilizarán funciones básicas del lenguaje, sin instalar módulos adicionales.
El sistema empleará bucles (while / MIENTRAS) y condicionales (if / SI) para el manejo de opciones.
La versión inicial del programa será escrita en pseudocódigo para su posterior implementación en Python.


MENÚ PRINCIPAL
# Paso 1: Inicializar variable de opción
opción = 0

# Paso 2: Bucle repetitivo que mantiene activo el menú hasta elegir "Salir"
while opción != 6:
    # Paso 3: Mostrar opciones del menú
    print("")
    print("       MENÚ PRINCIPAL       ")
    print("")
    print("1. Registrar usuario")
    print("2. Consultar datos")
    print("3. Modificar información")
    print("4. Eliminar registro")
    print("5. Generar reporte")
    print("6. Salir")
    print("=")

  # Paso 4: Leer la opción del usuario
   try:
        opción = int(input("Ingrese una opción: "))
    except ValueError:
        print("Debe ingresar un número válido.")
        opción = 0
        continue

# Paso 5: Condicionales para cada opción
  if opción == 1:
        # Acción para registrar usuario
        print("<acción registrar usuario>")

  elif opción == 2:
        # Acción para consultar datos
        print("<acción consultar datos>")

   elif opción == 3:
        # Acción para modificar información
        print("<acción modificar información>")

  elif opción == 4:
        # Acción para eliminar registro
        print("<acción eliminar registro>")

  elif opción == 5:
        # Acción para generar reporte
        print("<acción generar reporte>")

  elif opción == 6:
        print("Saliendo del programa...")

  else:
        print("Opción inválida. Intente nuevamente.")

        
<img width="1024" height="1536" alt="Diagrama de flujo" src="https://github.com/user-attachments/assets/6f5c17bf-ee63-4472-ac82-f42fff709449" />

