# Experiment 6
## 1. Find the domestic and international sales for each movie 
```sql
SELECT * FROM movies
INNER JOIN Boxoffice ON Movies. id = Boxoffice. Movie_id;
```
## 2.Show the sales numbers for each movie that did better internationally rather than domestically 
```sql
SELECT * FROM movies
INNER JOIN Boxoffice ON Movies. id = Boxoffice. Movie_id
where international_sales > domestic_sales;
```
## 3. List all the movies by their ratings in descending order
```sql
SELECT * FROM movies
INNER JOIN Boxoffice ON Movies. id = Boxoffice. Movie_id
 order by Rating desc;
 ```
 