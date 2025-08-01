1.  you can not use double operators like `120 > weight > 100` you have to use `AND` keyword, like `120 > weight AND 100 < weigth`

2.  Update the patients table for the allergies column. If the patient's allergies is null then replace it with 'NKA'

```sql
update patients
set allergies = 'NKA'
where allergies is null
```

3. Show first name and last name concatinated into one column to show their full name.

```sql
select concat(first_name,' ', last_name) as full_name from patients
```

4. Show first name, last name, and the full province name of each patient.

Example: 'Ontario' instead of 'ON'
![schema](./img/q4_schema.png 'q4_schema')

```sql
select patients.first_name, patients.last_name, province_names.province_name
from patients
inner join province_names on patients.province_id = province_names.province_id
```

5.  Show how many patients have a birth_date with 2010 as the birth year.

```sql
select count(*) from patients where birth_date between '2010-01-01' and '2010-12-31'
```

6. Show the first_name, last_name, and height of the patient with the greatest height.

```sql
select first_name, last_name, max(height) as  height from patients
```

7. Show all columns for patients who have one of the following patient_ids:
   1,45,534,879,1000

```sql
SELECT *
FROM patients
WHERE
  patient_id IN (1, 45, 534, 879, 1000);
```

8. Based on the cities that our patients live in, show unique cities that are in province_id 'NS'.

```sql
SELECT DISTINCT(city) AS unique_cities
FROM patients
WHERE province_id = 'NS';
```

9. Show unique birth years from patients and order them by ascending.

```sql
SELECT
  DISTINCT YEAR(birth_date) AS birth_year
FROM patients
ORDER BY birth_year;
```

10. Show unique first names from the patients table which only occurs once in the list.

For example, if two or more people are named 'John' in the first_name column then don't include their name in the output list. If only 1 person is named 'Leo' then include them in the output.

```sql
select first_name
from patients
group by first_name
having count(first_name) = 1
```

11. Show patient_id and first_name from patients where their first_name start and ends with 's' and is at least 6 characters long.

```sql
select patient_id, first_name
from patients
where
	first_name like 's____%s'
```

12. Show patient_id, first_name, last_name from patients whos diagnosis is 'Dementia'.

Primary diagnosis is stored in the admissions table.

```sql
select
	patients.patient_id,
    patients.first_name,
    patients.last_name
from patients
left join admissions on patients.patient_id = admissions.patient_id
where diagnosis = 'Dementia'
```

13. Display every patient's first_name.
    Order the list by the length of each name and then by alphabetically.
    > multiple ORDER BY values

```sql
select first_name
from patients
order by len(first_name) asc, first_name asc
```

14. Show the total amount of male patients and the total amount of female patients in the patients table.
    Display the two results in the same row.
    > nested SELECT-ion

```sql
SELECT
  (SELECT count(*) FROM patients WHERE gender='M') AS male_count,
  (SELECT count(*) FROM patients WHERE gender='F') AS female_count;
```

15. Show first and last name, allergies from patients which have allergies to either 'Penicillin' or 'Morphine'. Show results ordered ascending by allergies then by first_name then by last_name.
    > multiple ORDER BY statements

```sql
select
	allergies, first_name, last_name
from patients
where
	allergies = 'Penicillin' or allergies = 'Morphine'
order by allergies asc, first_name asc, last_name asc
```

16. Show patient_id, diagnosis from admissions. Find patients admitted multiple times for the same diagnosis.

```sql
SELECT
  patient_id,
  diagnosis
FROM admissions
GROUP BY
  patient_id,
  diagnosis
HAVING COUNT(*) > 1;
```

17. Show all allergies ordered by popularity. Remove NULL values from query.
    > pivot

```sql
select allergies, count(patient_id) as total_diagnosis
from patients
where allergies is not null
group by allergies
order by total_diagnosis desc
```

18. Show all patient's first_name, last_name, and birth_date who were born in the 1970s decade. Sort the list starting from the earliest birth_date.
    > between

```sql
select first_name, last_name, birth_date
from patients
where birth_date >= '1970-01-01' and birth_date <= '1979-12-31'
order by birth_date asc
```

19. We want to display each patient's full name in a single column. Their last_name in all upper letters must appear first, then first_name in all lower case letters. Separate the last_name and first_name with a comma. Order the list by the first_name in decending order
    EX: SMITH,jane
    > string functions

```sql
select concat( upper(last_name), ',', lower(first_name) )
from patients
order by first_name desc
```

20. Show the difference between the largest weight and smallest weight for patients with the last name 'Maroni'
    > nested selection

```sql
SELECT
  (MAX(weight) - MIN(weight)) AS weight_delta
FROM patients
WHERE last_name = 'Maroni';
```

21. Show all of the days of the month (1-31) and how many admission_dates occurred on that day. Sort by the day with most admissions to least admissions.
    > group by days
1. my implimentation

```sql
select day(admission_date) as day_number, count(*) as number_of_admissions
from admissions
group by day_number
order by number_of_admissions desc
```

2. alternative

```sql
SELECT *
FROM admissions
WHERE patient_id = 542
GROUP BY patient_id
HAVING
  admission_date = MAX(admission_date);
```

22. Show patient_id, attending_doctor_id, and diagnosis for admissions that match one of the two criteria:
1. patient_id is an odd number and attending_doctor_id is either 1, 5, or 19.
1. attending_doctor_id contains a 2 and the length of patient_id is 3 characters.
    > modulas, IN, LIKE, LEN

```sql
select
	patient_id,
    attending_doctor_id,
    diagnosis
from admissions
where
	(
      patient_id % 2 = 1 and attending_doctor_id in (1,5,19)
    )
    or (
    	attending_doctor_id like '%2%' and len(patient_id) = 3
    )
```

23. Show first_name, last_name, and the total number of admissions attended for each doctor.
    Every admission has been attended by a doctor.

1. my solution

```sql
select
	doctors.first_name,
    doctors.last_name,
    count(admissions.patient_id) as admissions_total
from doctors
join admissions on doctors.doctor_id = admissions.attending_doctor_id
group by doctor_id
```

2. alt

```sql
SELECT
  first_name,
  last_name,
  count(*) as admissions_total
from admissions a
  join doctors ph on ph.doctor_id = a.attending_doctor_id
group by attending_doctor_id
```

24. For each doctor, display their id, full name, and the first and last admission date they attended.

    > MIN, MAX, CONCAT

1.

```sql
select
	doctor_id,
    concat(first_name, ' ',last_name) as full_name,
    MIN(admissions.admission_date) as first_admission,
    max(admissions.admission_date) as last_admission
from doctors
inner join admissions on doctors.doctor_id = admissions.attending_doctor_id
group by doctor_id
```

2.

```sql
select
  doctor_id,
  first_name || ' ' || last_name as full_name,
  min(admission_date) as first_admission_date,
  max(admission_date) as last_admission_date
from admissions a
  join doctors ph on a.attending_doctor_id = ph.doctor_id
group by doctor_id;
```

25. Display the total amount of patients for each province. Order by descending.

```sql
select
	province_names.province_name,
	count(*) as patient_count
from patients
inner join province_names on province_names.province_id = patients.province_id
group by province_name
order by patient_count desc
```

26. For every admission, display the patient's full name, their admission diagnosis, and their doctor's full name who diagnosed their problem.

```sql
select
	concat( p.first_name, ' ', p.last_name) as full_name,
    a.diagnosis,
   	concat( d.first_name, ' ', d.last_name) as doctor_name
from patients p
inner join admissions a on p.patient_id = a.patient_id
inner join doctors d on a.attending_doctor_id = d.doctor_id

```

27. display the first name, last name and number of duplicate patients based on their first name and last name.
    Ex: A patient with an identical name can be considered a duplicate.

```sql
select
	first_name,
    last_name,
    count(*) as num_of_duplicates
from patients
group by first_name, last_name
having num_of_duplicates > 1
```

28. Display patient's full name,
    height in the units feet rounded to 1 decimal,
    weight in the unit pounds rounded to 0 decimals,
    birth_date,
    gender non abbreviated.

Convert CM to feet by dividing by 30.48.
Convert KG to pounds by multiplying by 2.205.

> CASE, CONCAT, ROUND

```sql
select
	concat(first_name, ' ',last_name) as patient_name,
    round(height / 30.48, 1) as height,
    round(weight * 2.205, 0) as weight,
    birth_date,
    case
    	when gender = 'M' then 'MALE'
    	when gender = 'F' then 'FEMALE'
    end as gender

from patients
```

29. Show patient_id, first_name, last_name from patients whose does not have any records in the admissions table. (Their patient_id does not exist in any admissions.patient_id rows.)
    > nested SELECT in IN clause

```sql
select
	patient_id,
    first_name,
    last_name
from patients
where patient_id not in(
		select patient_id from admissions
	)
```

30. Display a single row with max_visits, min_visits, average_visits where the maximum, minimum and average number of admissions per day is calculated. Average is rounded to 2 decimal places.

```sql
select
	Max(count) as max_visits,
	min(count) as min_visits,
	Round((sum(count)*1.0)/count(count), 2) as avg_visits
from (
select count(admission_date) as count
from admissions
group by admission_date
  )

```

31. Show all of the patients grouped into weight groups.
    Show the total amount of patients in each weight group.
    Order the list by the weight group decending.

For example, if they weight 100 to 109 they are placed in the 100 weight group, 110-119 = 110 weight group, etc.

```sql
select
	count(*) as patients_in_group,
	floor(weight / 10) *10 as weight_group
from patients
group by weight_group
order by weight desc

select floor(weight / 10) *10 as weight_group from patients

```

32. Show patient_id, weight, height, isObese from the patients table.
    Display isObese as a boolean 0 or 1.
    Obese is defined as weight(kg)/(height(m)2) >= 30.
    weight is in units kg.
    height is in units cm.

```sql
SELECT patient_id, weight, height,
  (CASE
      WHEN weight/(POWER(height/100.0,2)) >= 30 THEN
          1
      ELSE
          0
      END) AS isObese
FROM patients;
-- If you divide an int by an int you will get an int. Dividing an int by a float will return a float.
-- That's why you have to divide by 100.0 and not 100.
-- Use CAST(variable_name AS FLOAT) function if you are dividing by two variables.
```

33. Show patient_id, first_name, last_name, and attending doctor's specialty.
    Show only the patients who has a diagnosis as 'Epilepsy' and the doctor's first name is 'Lisa'

Check patients, admissions, and doctors tables for required information.

```sql
SELECT
  p.patient_id,
  p.first_name AS patient_first_name,
  p.last_name AS patient_last_name,
  d.specialty AS attending_doctor_specialty
FROM patients p
  JOIN admissions a ON a.patient_id = p.patient_id
  JOIN doctors d ON d.doctor_id = a.attending_doctor_id
WHERE
  d.first_name = 'Lisa' and
  a.diagnosis = 'Epilepsy'
```

34. All patients who have gone through admissions, can see their medical documents on our site. Those patients are given a temporary password after their first admission. Show the patient_id and temp_password.

The password must be the following, in order:

1. patient_id
2. the numerical length of patient's last_name
3. year of patient's birth_date

```sql
SELECT
  DISTINCT P.patient_id,
  CONCAT(
    P.patient_id,
    LEN(last_name),
    YEAR(birth_date)
  ) AS temp_password
FROM patients P
  JOIN admissions A ON A.patient_id = P.patient_id


```

35. Each admission costs $50 for patients without insurance, and $10 for patients with insurance. All patients with an even patient_id have insurance.

Give each patient a 'Yes' if they have insurance, and a 'No' if they don't have insurance. Add up the admission_total cost for each has_insurance group.

```sql
SELECT
CASE WHEN patient_id % 2 = 0 Then
    'Yes'
ELSE
    'No'
END as has_insurance,
SUM(CASE WHEN patient_id % 2 = 0 Then
    10
ELSE
    50
END) as cost_after_insurance
FROM admissions
GROUP BY has_insurance;
```

36. Show the provinces that has more patients identified as 'M' than 'F'. Must only show full province_name

```sql
select
	province.province_name
from province_names province
right join patients p on p.province_id = province.province_id
group by province_name
having
	count( case when p.gender = 'M' then 1 end)
    > count( case when p.gender = 'F' then 1 end)
```

37. We are looking for a specific patient. Pull all columns for the patient who matches the following criteria:

-   First_name contains an 'r' after the first two letters.
-   Identifies their gender as 'F'
-   Born in February, May, or December
-   Their weight would be between 60kg and 80kg
-   Their patient_id is an odd number
-   They are from the city 'Kingston'

```sql
SELECT *
FROM patients
WHERE
  first_name LIKE '__r%'
  AND gender = 'F'
  AND MONTH(birth_date) IN (2, 5, 12)
  AND weight BETWEEN 60 AND 80
  AND patient_id % 2 = 1
  AND city = 'Kingston';
```

38. Show the percent of patients that have 'M' as their gender. Round the answer to the nearest hundreth number and in percent form.

```sql
select
	concat (round(
    	((select count(*) from patients where gender = 'M')
      	/ cast(count(*) as float)) * 100.0 ,
      	2
    ) , '%') aS m_ratio
from patients
```

39.
