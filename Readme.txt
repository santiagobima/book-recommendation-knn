Para realizar este tarbajo, he utilizado un modelo de filtrado colaborativo basado en similitud de usuarios, también llamado Knn.

El sistema se construye a partir de una matriz usuario–libro donde cada celda representa la puntuación que un usuario ha dado a un libro.

Se han generado recomendaciones personalizadas para 5 usuarios aleatorios, mostrando los 10 libros más valorados por cada uno y los 10 libros recomendados.

En la mayoría de los casos, las recomendaciones muestran una alta coherencia temática y de autor: por ejemplo, usuarios que leen de Jane Austen reciben otros títulos de la misma autora, y quienes leen fantasía épica obtienen autores similares.

En relacion a las dificulates encontradas podria decir que  el dataset contiene muchos usuarios con pocas valoraciones y algunos libros tienen pocas valoraciones globales, reduciendo la calidad de las predicciones.


En relación a mi aprendizaje, podría decir que entendí en profundidad cómo la escasez de datos  afecta el rendimiento de los sistemas colaborativos. Por otro laddo tambièn vi que los resultados mejoran limitando los usuarios a aquellos con un número mínimo de libros valorados.

En relaciòn a los pròximos pasos: cro que  sería interesante incorporar metadatos de libros (género, autor, año) para enriquecer las recomendaciones y explicar mejor los resultados y llegar a una mejor accuaracy de los mismos.