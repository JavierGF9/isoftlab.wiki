Página dedicada a documentación Testing.  

# Informe  
**Clase:**  
GestorProducto  

{| class="wikitable"
|-
! Cargo !! Coste por hora !! Horas por empleado !! Coste por empleado !! Coste total
|-
| Analistas || 90€ || 31 || 2790€ || 5580€
|-
| Diseñadores || 60€ || 27 || 1620€ || 3240€
|-
| Programadores || 30€ || 74 || 2220€ || 8880€
|-
| Testers || 20€ || 20 || 400€ || 3200€
|}

{| class="wikitable"
|-
! Parámentro !! Clases de equivalencia !! Valores
|-
| lista || lista no vacía || cancs.conseguirTodasCanciones();
|-
|   || lista vacía || Cancion[] list = {};
|-
| id || (-inf, 0] || 100
|- 
|   || (0, 3] || 2
|- 
|   || (3, +inf) || 50
|-
|   ||   || 0 v.límite
|-
|   ||   || 3 v.límite
|}