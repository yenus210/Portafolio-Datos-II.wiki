# 5/11/2019
En esta clase se continuo explicando algunos detalles sobre SQL, además de la segunda actividad del portafolio en la cual realizamos un mapa conceptual de algunos temas del curso.
__________________________________________________________________________________________ 

`Insert into table sql `

__________________________________________________________________________________________ 
### Para añadir datos a la tabla
`INSERT INTO <table>`

`(caampo2, campo3, campo4, campo1, campo6)`

`VALUES`

`(“”,””,””,””,””)`

`(“”,””,””,””,””)`

__________________________________________________________________________________________ 
### Para eliminar datos a la tabla
`DELETE FROM Estudiante `

`WHERE carnet = '2000648798' `

`UPDATE Notas `

`Set nota ='80' `

`WHERE idCurso = '1' `
__________________________________________________________________________________________ 
### Para seleccionar datos a la tabla
`SELECT * FROM Notas `

`SELECT * FROM Estudiante WHERE carnet = '2016874598' `

`SELECT carnet, nombre FROM Estudiante WHERE carnet = '2016874598' `

`SELECT * FROM Estudiante A WHERE A.carnet = '2016874598' `

`SELECT * FROM Estudiante A WHERE A.edad BETWEEN 15 AND 30 `

`SELECT * FROM Estudiante A WHERE A.nombre LIKE '%O%' `

`SELECT * FROM Estudiante E INNER JOIN Notas N ON E.carnet = N.carnet `

`SELECT * FROM Estudiante E INNER JOIN Notas N ON E.carnet = N.carnet WHERE E.carnet IN ('2018114278') `

`SELECT E.carnet, N.idCurso, N.nota FROM Estudiante E INNER JOIN Notas N ON E.carnet = N.carnet WHERE E.carnet IN (2018114278)`

 
## Mapa conceptual Realizado
![mapa conceptual](https://github.com/yenus210/Portafolio-Datos-II/blob/master/MapaConceptualAlgoritmos.png)

