When studying the book , have a web browser on the page 
[unconfirmed errata](http://www.oreilly.com/catalog/errataunconfirmed.csp?isbn=9780596520847)
although sometimes the readers complain about things that have been fixed , or they just state things wrong!

## CHAPTER 2
### SQL Examples 
page 10 

## CHAPTER 3

### Exercise 3-3
The solution of the book is a very simplistic one. 

`SELECT DISTINCT open_emp_id FROM account ;`

Here is something better 

`SELECT DISTINCT employee.emp_id,employee.fname,employee.lname,employee.title FROM account INNER JOIN employee ON employee.emp_id = account.open_emp_id ;`

### Exercise 3-4
The solution of the book is not full. Even the readers that have posted in the unconfirmed errata have not provided something good (as of May 2016).
`SELECT p.product_cd,a.cust_id,a.avail_balance FROM product p INNER JOIN account a ON p.product_cd = a.product_cd WHERE p.product_type_cd = 'ACCOUNT';`

Here is my full solution 

`SELECT p.product_cd,a.cust_id,a.avail_balance FROM product p INNER JOIN account a ON p.product_cd = a.product_cd WHERE p.product_type_cd = 'ACCOUNT' ORDER BY p.product_cd, a.cust_id;`