<p align="center"><a href="docs/index.html"><img src="https://raw.githubusercontent.com/tzayadet/CTF/main/docs/assets/ctf-arena.png?v=embroidered" alt="Bandera morada y radar de la serie CTF Arena" width="100%"></a></p>

<h1 align="center">Codewars</h1>

<p align="center">
  <a href="docs/index.html"><img src="https://img.shields.io/badge/Ver-Portada-CCFA59?style=for-the-badge&amp;labelColor=161322" alt="Ver el HTML"></a>
  <a href="https://tzayadet.github.io/CTF/"><img src="https://img.shields.io/badge/Serie-CTF%20Arena-BE9BFC?style=for-the-badge&amp;labelColor=161322" alt="CTF Arena"></a>
</p>

Reuní cinco ejercicios de Python y una consulta SQL. Incluí pruebas para comprobar las soluciones de Python.

## Ejercicios

| Práctica | Objetivo | Archivo |
| --- | --- | --- |
| Even or Odd | Devuelve `Even` o `Odd` según la paridad del número. | [Ver](even_or_odd.py) |
| Hello, Name or World! | Saluda usando el nombre proporcionado. Si está vacío, devuelve `Hello, World!`. | [Ver](hello_name_or_world.py) |
| Make Upper Case | Convierte el texto a mayúsculas. | [Ver](make_upper_case.py) |
| Multiply | Devuelve el producto de dos valores. | [Ver](multiply.py) |
| Quarter of the year | Devuelve el trimestre correspondiente a un mes entre 1 y 12. | [Ver](quarter_of_the_year.py) |
| Simple WHERE and ORDER BY | Devuelve las personas mayores de 50 años, de mayor a menor edad. | [Ver](sql_simple_where_order_by.sql) |

## Pasos

1. Leo el enunciado e identifico el valor de retorno.
2. Escribo la solución y compruebo casos representativos.
3. Ejecuto las pruebas de Python desde la raíz del repositorio.

**Herramientas.** Python, unittest y un entorno SQL con la tabla `people`.

```bash
python -m unittest discover -s tests -v
```

## Código

```sql
SELECT *
FROM people
WHERE age > 50
ORDER BY age DESC;
```
