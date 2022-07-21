Herramienta que nos ayuda si tenemos un bug o un fallo ´pdb´

Desde linea de comandos 


`python -m pdb my_script.py`-> Esto hara que el depurador pare la ejecucion del programa en la primera sentencia que se encuentre.

** Desde dentro del script

Se pueden asignar diferentes break points. Esto se puede hacer con el metodo `pdb.set_trace()`

<img width="268" alt="image" src="https://user-images.githubusercontent.com/10648800/180267849-dbf716dc-f0b4-463e-8001-b9760379100c.png">


<img width="559" alt="image" src="https://user-images.githubusercontent.com/10648800/180268003-babbbba5-cef9-4546-bd70-d1003dc87277.png">

En las versiones superiores a 3.7 puedes usar `breakpoint()`


