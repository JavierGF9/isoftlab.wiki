# Resultados de los informes iniciales

## PMD

PMD encontró dos problemas con nuestro código, ambos errores se refieren a _imports_ sin usar en el código.

## FindBugs

FindBugs encontró 24 posibles problemas en el código. Los errores encontrados son de los siguientes tipos:

- Código malicioso
- Errores de correctitud
- Errores de seguridad
- Errores de rendimiento
- Errores experimentales

![](https://github.com/JavierGF9/isoftlab/blob/master/wiki/findbugs-0.png)
![](https://github.com/JavierGF9/isoftlab/blob/master/wiki/findbugs-1.png)
![](https://github.com/JavierGF9/isoftlab/blob/master/wiki/findbugs-2.png)
![](https://github.com/JavierGF9/isoftlab/blob/master/wiki/findbugs-3.png)
![](https://github.com/JavierGF9/isoftlab/blob/master/wiki/findbugs-4.png)

# Definición del plan de mantenimiento

Lo primero que haremos será eliminar esos _imports_ inútiles en el código. Después de eso, en base al informe de FindBugs los errores que más prioridad van a tener asignados son los de seguridad, rendimiento, correctitud, código malicioso y experimentales. Por lo tanto eliminaremos los errores existentes en este orden.

# Plan de mantenimiento realizado

Se ha procedido a eliminar todos aquellos _bugs_ que aparecían reflejados en el informe de FindBugs. Se ha conseguido, así, la eliminación total de todos lo que aparecía en el informe. Actualmente en nuestro código ni PMD ni FindBugs nos avisan de algún problema potencial. Por lo tanto, nuestra mejora de calidad ha sido completa.