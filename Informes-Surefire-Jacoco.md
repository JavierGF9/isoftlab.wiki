## Informe inicial ##
### Surefire ###
Surefire con errores sin corregir.
![](https://github.com/JavierGF9/isoftlab/blob/master/wiki/SurefireError1.PNG?raw=true)
![](https://github.com/JavierGF9/isoftlab/blob/master/wiki/SurefireError2.PNG)  

Tras estas pruebas se corrigieron los errores en TestProducto, en cada test: "Cancion compra = new Cancion()" por "Cancion compra = null" para poder ejecutar el test de _assertNull(compra)_ y probar si sigue siendo un null o ha adquirido valor quedando: 

![](https://github.com/JavierGF9/isoftlab/blob/master/wiki/SurefireValido1.PNG)  
![](https://github.com/JavierGF9/isoftlab/blob/master/wiki/SurefireValido2.PNG)  

### Jacoco ###
![](https://github.com/JavierGF9/isoftlab/blob/master/wiki/JacocoError1.PNG)  

## Informe añadido ##
### Surefire ###
![](https://github.com/JavierGF9/isoftlab/blob/master/wiki/SurefireError1_2.PNG)
![](https://github.com/JavierGF9/isoftlab/blob/master/wiki/SurefireError2_2.PNG)
![](https://github.com/JavierGF9/isoftlab/blob/master/wiki/JacocoError2.PNG)

Tras añadir más casos de prueba nos encontramos con varios fallos, por lo que examinamos el código y nos damos cuenta de que en el test faltan importar varias clases para poder generar objetos de esas clases, tras ello nos encontramos con esto:

![](https://github.com/JavierGF9/isoftlab/blob/master/wiki/SurefireError3_1.PNG)
![](https://github.com/JavierGF9/isoftlab/blob/master/wiki/SurefireError3_2.PNG)
![](https://github.com/JavierGF9/isoftlab/blob/master/wiki/SurefireError3_3.PNG)

Observamos que tenemos un fallo en el test de añadir canciones, concretamente en el caso A1 (lista existente con canción existente).  
Arreglamos el error observando el código y corrigiendo un constructor que estaba vacío al leer los datos de la base de datos.

![](https://github.com/JavierGF9/isoftlab/blob/master/wiki/SurefireValido1_2.PNG)
![](https://github.com/JavierGF9/isoftlab/blob/master/wiki/SurefireValido2_2.PNG)
![](https://github.com/JavierGF9/isoftlab/blob/master/wiki/JacocoValido2.PNG)

