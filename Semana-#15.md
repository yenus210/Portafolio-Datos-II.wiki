# 31/10/2019
El profesor nos dio una breve introducción a SQL, en la cual creamos una base de datos y le agregamos unas tablas basadas en un ejemplo sobre notas en el TEC, asociadas a cursos y estudiantes, además hicimos el quiz 8 y el quiz 9 en grupo.

### Script para crear una tabla en SQL

`CREATE TABLE Nota(`
`idCurso varchar(50) NOT NULL,`
`carnet varchar(10) NOT NULL,`
`nota int NOT NULL,`
`FOREIGN KEY (idCurso) REFERENCES`
`Curso(idCurso),`
`FOREIGN KEY (carnet) REFERENCES`
`Estudiante(carnet),`
`);`