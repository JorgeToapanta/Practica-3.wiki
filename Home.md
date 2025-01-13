# SISTEMAS OPERATIVOS I
Script en bash Práctica Unidad 3 
Jorge Toapanta
Bryan Guanotuña
`console.log('¡Hola, mundo!');`

# Resumen
Este proyecto tiene como objetivo la documentación, en lo que respecta el uso de comandos en la terminal de Centos stream 9, para generar y configurar un script ejecutable desde bash. Implementando las bases y ciclos dentro de programación para cumplir con los requisitos que se desea pedir en nuestro archivo.
# Introducción
Hasta el momento se ha obtenido los conocimientos básicos desde la terminal en Centos así como el trabajo e interacción solo con comandos lo que permite generar destrezas para entrar en temas relacionados con archivos ejecutables denominados Scripts. Hasta hacer uso de funciones y ciclos usadas en actividades de lógica de programación.   

Cabe recalcar sobre en lo que programación concierne se debe ser minucioso con el proceso tanto como de su estructura, el ciclo que se emplee, como sus condicionales y ordenes que esta nos permite generar. Ya que es lo que es un Script en pocas palabras, para ello aplicaremos nuestro conocimiento adquirido hasta este punto.

Así como existen ciclos, variables entre otros dentro de la programación. Existen de igual manera herramientas que se implementan para generar en nuestro Script una orden de salida en específico generando eficiencia como la de una respuesta en concreto en lo que se desee en este caso AWK.

## Objetivos
### Objetivo General
* Desarrollar un script ejecutable en bash dentro del entorno de Linux para la automatización de tareas de procesamiento de texto y extracción de información del sistema. 
### Objetivos Específicos
* Automatizar la extracción y visualización de información de texto mediante scripts.
* Evaluar un correcto funcionamiento de scripts desarrollados en bash aplicando criterios de adaptabilidad a cambios futuros.
* Reconocer las herramientas como los ciclos implementados dentro de un entorno de programación.
* Hacer uso de comandos aprendidos hasta el momento.
# Desarrollo
Si hablábamos de la herramienta AWK dentro de Centos podemos decirlo en términos genérales que este nos permite buscar como procesar o hasta la posibilidad modificar nuestra salida de texto según lo que se pida o se necesite.[2]
Existen un sin numero de usos y combinaciones, en el siguiente Script generado se aprecian muchos de ellos asi como el uso de ciertos delimitadores.

## Script 1:
En este lo que se busca es generar un script que se ejecute que contenga las siguientes opciones a través de un menú.

1. Listar los usuarios existentes en el sistema.

function listar_usuarios {
    echo "Usuarios en el sistema:"
    cut -d: -f1 /etc/passwd   #(-f1 para especificar cada linea del archico, -d: como delimitador)       
}

2. Listar todos los grupos existen en el sistema.

function listar_grupos {
    echo "Grupos en el sistema:"
    cut -d: -f1 /etc/group
}

3. Listar las terminales disponibles en el sistema.

function listar_terminales {
    echo "Terminales disponibles en el sistema:"
    ls /dev/pts
}

4. Elejir un usuario o ingrese el nombre de usuarios y muestre a que grupos pertenece.

function grupos_usuario {
    read -p "Ingrese el nombre del usuario: " usuario
    if id "$usuario" &>/dev/null; then
        echo "Grupos a los que pertenece $usuario:"
        groups $usuario
    else
        echo "Error: El usuario $usuario no existe."
    fi
}

5. Elijir un grupo o ingrese el nombre de grupo y muestre los usuarios de ese grupo.

function usuarios_grupo {
    read -p "Ingrese el nombre del grupo: " grupo
    if getent group "$grupo" &>/dev/null; then
        echo "Usuarios en el grupo $grupo:"
        getent group "$grupo" | awk -F: '{print $4}' #(En este caso se usa getent para obtener información del grupo y awk para extraer lo usuraios)
    else
        echo "Error: El grupo $grupo no existe."
    fi
}

6. Para Mostrar todo la informacion disponible respecto a un usuario.

#Con read -p: solicitamos al usario que ingrese un nombre
#Con if id "$usuario" &>/dev/null: Verificamos si el usuario esta dentro de nuestro archivo

En cada uno de las opciones se debe validar que el usuario o grupo existan, caso contrario mostrar mensaje de error.

#Para que nos de un error en casoi de no validar un nombre usamos la funcion else (fi para terminar el proceso o búsqueda)

function info_usuario {
    read -p "Ingrese el nombre del usuario: " usuario
    if id "$usuario" &>/dev/null; then
        echo "Información del usuario $usuario:"
        id $usuario
        echo "Grupos:"
        groups $usuario
        echo "Terminal:"
        last -a $usuario | head -n 1
        echo "Permisos:"
        sudo -lU $usuario
        echo "Contraseña:"
        sudo chage -l $usuario
    else
        echo "Error: El usuario $usuario no existe."
    fi
}

#While como aprendimos es un bucle infinito en eeste caso hasta que se escoja la opción de exit.

#Usamos case para evaluar una o varias variables o en este caso para especificar el fin de la estructura.

while true; do
    echo "Menú:"
    echo "1. Listar los usuarios existentes en el sistema"
    echo "2. Listar todos los grupos existen en el sistema"
    echo "3. Listar las terminales disponibles en el sistema"
    echo "4. Elija un usuario o ingrese el nombre de usuarios y muestre a que grupos pertenece"
    echo "5. Elija un grupo o ingrese el nombre de grupo y muestre los usuarios de ese grupo"
    echo "6. Mostrar toda la información disponible respecto a un usuario"
    echo "7. Salir"
    read -p "Seleccione una opción: " opcion

    case $opcion in
        1) listar_usuarios ;;
        2) listar_grupos ;;
        3) listar_terminales ;;
        4) grupos_usuario ;;
        5) usuarios_grupo ;;
        6) info_usuario ;;
        7) exit ;;
        *) echo "Opción no válida. Intente de nuevo." ;;
    esac
done

## Script 2

En este Script lo que se busca será un filtrado con un a lista generada previamente, lo que nos encargamos en este con la herramienta de Mobaxterm, de subir el archivo con la lista de nombres de estudiantes.

En este ejemplo usamos Awk para realizar un filtrado de los puntos en especificimo que se detallan a continuación.

#Nombre del archivo
archivo="logs_01SO01-Oct24–Mar25_20241221-0944.csv"


1. Filtrado  para ver la lista con valores únicos de ¨Nombre completo de usuario¨, ¨Nombre de evento¨ e ¨Dirección IP¨:

#Verificar si el archivo existe

if [[ ! -f $archivo ]]; then
    echo "Error: El archivo $archivo no existe."
    exit 1
fi

#Mostrar encabezados

echo -e "Nombre completo del usuario\t\tNombre de evento\t\tDirección IP"

#Combinar los valores únicos y mostrarlos de forma ordenada

awk -F',' '
BEGIN {
    printf "%-40s %-30s %-20s\n", "Nombre completo del usuario", "Nombre de evento", "Dirección IP";
    print "-------------------------------------------------------------------------------------"
}
{
    # Crear una clave única para cada combinación de usuario, evento e IP
    clave = $2 "|" $6 "|" $9
    # Contar las ocurrencias de cada clave
    ocurrencias[clave]++
}
END {
    for (clave in ocurrencias) {
        # Solo imprimir si la clave aparece una vez
 if (ocurrencias[clave] == 1) {
            split(clave, campos, "|")
            printf "%-40s %-30s %-20s\n", campos[1], campos[2], campos[3]
        }
    }
}
' "$archivo"

En este punto ya se tiene el comando o script básico para los siguientes puntos se implementan, líneas de comando con bucles y condicionales como combinaciones para obtener cierto salida en específico mediante el uso del menú programado.


2. Seleccionar un nombre completo de usuario (por medio de menú o ingreso desde teclado) y de tal usuario visualice ¨Nombre de evento¨ y la marca de tiempo (hora y fecha)
3. De está selección generamos un archivo de salida separado por ¨;¨ con el nombre de archivo ¨usuario-fechaActual.csv¨

if [[ ! -f $archivo ]]; then
    echo "Error: El archivo $archivo no existe."
    exit 1
fi

#Para mostrar el menú

function mostrar_menu {
    echo "Seleccione un nombre completo de usuario:"
    # Extraer nombres únicos de usuarios
    awk -F',' 'NR > 1 {print $2}' "$archivo" | sort -u | nl
}

#Función para generar el archivo de salida

function generar_archivo_salida {
    usuario=$1
    fecha_actual=$(date +%d_%m_%Y)
    nombre_archivo="${usuario// /_}-$fecha_actual.csv"

    # Filtrar eventos y marcas de tiempo para el usuario seleccionado
    awk -F',' -v user="$usuario" '
    BEGIN { OFS=";"; print "Nombre de evento", "Marca de tiempo" }
    $2 == user { print $6, $1 }  # $6 es el nombre del evento, $1 es la marca de tiempo
    ' "$archivo" > "$nombre_archivo"

#Verificar si el archivo fue creado correctamente

    if [[ -s "$nombre_archivo" ]]; then
        echo "Archivo generado: $nombre_archivo"
    else
        echo "No se encontraron eventos para el usuario: $usuario"
        rm "$nombre_archivo"  # Eliminar el archivo vacío
    fi
}

#Este sera el Menú principal [1]

while true; do
    mostrar_menu
    echo -n "Ingrese el número del usuario (o 'q' para salir): "
    read opcion

    if [[ $opcion == "q" ]]; then
        echo "Saliendo..."
        exit 0
    fi

    #Validar entrada

    if ! [[$opcion =~ ^[0-9]+$ ]]; then
echo "Opción inválida. Intente nuevamente."
        continue
    fi

    #Para obtener el nombre del usuario seleccionado

    usuario=$(awk -F',' 'NR == '"$opcion"' + 1 {print $2}' "$archivo")

    if [[ -z $usuario ]]; then
        echo "Usuario no encontrado. Intente nuevamente."
        continue
    fi

    #Generar el archivo de salida

    generar_archivo_salida "$usuario"
done

4. Con el Script terminado  se comprueba su funcionamiento así como dentro de la terminal o lo que hacemos es enviarlo desde nuestro servidor hasta Windows y lo ejecutamos desde Excel en donde se debe de ejecutar de igual manera con la orden que se desee visualizar.

# Conclusiones
Este código en si presenta la creación y ejecución de un script que se ejecute tanto como dentro del sistema CentOS o ya sea en Windows mediante la opción de enviar desde el servidor. El script permite listar usuarios, grupos y terminales, así como mostrar información detallada de usuarios y grupos así la implementación de este script facilita la administración del sistema de manera eficiente y organizada.
# Recomendaciones 
- Este proyecto aplica lo esencial hasta lo complejo dentro de progrmación lo que contar con bases del tema será escencial.
- Aplicando todo el código de nuestro script seremos capaces de generar búsquedas dentro de un archivo se texto lo que nos permite implementar en otros aspectos siempre y cuando se entienda la lógica de funcionamiento.
- Al hacer este tipo de prácticas quizá no se obtengan los resultados que se buscan a la primera, la constancia y revisión de errores nos permite generar destrezas para resolver dudad y problemas.
# Referencias
* [1] «Bucles y condicionales – Programación para la bioinformática». https://blogs.upm.es/estudiaciencia/bucles-y-condicionales/
* [2] J. Carles, «Uso del comando AWK en Linux y UNIX con ejemplos», Geekland, 10 de octubre de 2021. https://geekland.eu/uso-del-comando-awk-en-linux-y-unix-con-ejemplos/?form=MG0AV3
* [3] D. A, «/etc/passwd, ¿qué es este archivo y para que sirve?», Ubunlog, 17 de febrero de 2022. [En línea]. Disponible en: https://ubunlog.com/etc-passwd/
