Welcome to the poultry-management-api wiki!


## Tables

1. Users

>   * name 
>   * phone
>   * email
>   * role
>   * password

2. Farms
  
>   * name
>   * descriptions
>   * country
>   * location

3. FarmUsers

>   * farm
>   * user
>   * role

4. Farming Methods

> * title
> * description

5. Chicken Types

> * title
> * description

6. Stock

> * farming_method (reference FarmingMethods) > free-range, deep litter, battery system, fold system
> * date-of-birth
> * breed
> * type (reference ChickenTypes)
> * quantity
> * notes
> * title

7. Growth

> * age
> * weight
> * notes
> * stock (foreign key)

8. Mortalities

> * age
> * cause_of_death
> * quantity
> * notes
> * stock (foreign key)

9. Vaccines

* 

