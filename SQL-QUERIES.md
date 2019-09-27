## ## ADD MR AND MS PREFIX BEFORE NAME AND DISPLAY AS FULLNAME
 -> SELECT
    ->       CASE
    ->           WHEN gender = 'M'
    ->              THEN CONCAT('Mr. ', first_name, ' ', last_name)
    ->           ELSE
    ->              CONCAT('Ms. ', first_name, ' ', last_name)
    ->        END AS `FULL NAME`
    -> FROM student WHERE first_name LIKE 'A%';


## CALCULATE AGE 
  -> SELECT (2019-YEAR(DOB)) FROM STUDENT

