# <centre> EXPERIMENT3
## 1.Find all the Toy Story movies
```sql
SELECT * FROM movies where Title LIKE "Toy Story%";
```
## 2.Find all the movies directed by John Lasseter
```sql
SELECT * FROM movies where director like 'John Lasseter';
```
## 3.Find all the movies (and director) not directed by John Lasseter
```sql
SELECT * FROM movies where director not like 'John Lasseter';
```
## 4. Find all the WALL-* movies
```sql
 SELECT * FROM movies where title like 'Wall%';
 ```
