Raid:

Reconocimiento de Objetos usando Machine Learning:

Se aplicaron bibliotecas open source TensorFlow, desarrollada por Google Brain, para reconocer el objeto de la imagen introducida. La interacción fue realizada con bibliotecas provistas para Java. Cuando se agrega una imagen desde el cliente, esta viaja al server como un string con encoding en Base64; una vez ahí, se convierte a un array de bytes. 
La clase ObjectRecognizer utiliza un modelo de machine learning compilado común, conocido como Inception. Existen diferentes versiones, en este proyecto se usó la versión 3, como un grafo que es leído por el objeto Tensor del ObjectRecognizer. Además, se adjuntó un archivo de texto con los posibles resultados de las descripciones.
Primero, el modelo se convierte a bytes, luego se introducen este y la imagen (en bytes también), a los métodos de TensorFlow. El resultado es un conjunto de posibles resultados (matches), junto con la probabilidad en porcentaje. De estas se toma solo la mayor, y se asigna a la descripción de cada imagen.