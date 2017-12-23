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