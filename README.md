## Tarea 1 -Red Social-

## Integrantes
Martin Nicolas Duran Salinas, 22.105.065-7
Fernanda Sofia Cerda Toledo, 21.921.678-5


## Descripción del proyecto
Este proyecto busca implementar un sistema de gestión mediante "índices invertidos" simulado a partir de un dataset de "Yelp"
utilizando los índices invertidos construidos en memoria dinámica para aumentar la eficiencia de búsqueda tanto como de palabras
para la búsqueda de usuarios y sus amigos en la plataforma.


## Ejecución
Este proyecto está diseñado para correr en Python.
1.Asegúrese de tener la versión de Python más reciente.
2.Los archivos "yelp_academic_dataset_review.json" y "yelp_academic_dataset_user.json" deben estar obligatoriamente en la misma
carpeta que los scripts.
3.Para realizar la "limpieza" de los archivos .json, deberá ejecutar "csv_friends_script.py" y "csv_userReview_script.py" y se le deberán
crear 2 archivos csv con los nombres : "amigos_reducidos.csv" y "posts_reducido.csv"
4.En caso de querer realizar una búsqueda de palabras clave en los post dirigirse a "index_post.py" y modificar a conveniencia la
lista ya creada (palabras_a_probar = ["food", "awesome", "terrible"]) con las palabras que desee buscar, el resultado aparecerá en la terminal
5.En caso de necesitar buscar la conexión de amigos de un usuario en específico dirigirse a "index_users.py" y modificar la variable (nombre_buscado = "Rob") con el nombre que desee buscar, el resultado aparecerá en la terminal
 

## Estructura de datos utilizada
1. °Índice invertido de usuarios° : Se utilizó la estructura de un diccionario, donde las claves para acceder a este serán los "nombres 
sociales" y el valor asociado será un tipo de dato abstracto llamado "lista enlazada", esta lista gestiona objetos tipo "NodoAmigo"
guardados en memoria dinámica gracias a la utilización adecuada de punteros, los cuales guardan el id de cada contacto junto a su
siguiente referencia (siguiente en la lista).

2. °Índice invertido de publicaciones° : Se utilizó un diccionario nativo de Python donde la "clave" es una palabra individual la cual
fue previamente procesada para eliminar "stopwords". El valor asociado a las palabras es una ListaPosteo, esta lista dinámica
encadena objetos tipo "Nodo post", almacenando las referencias directas a los identificadores (palabras) de los post que contienen
dicha palabra

# Datos
