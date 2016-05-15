When studying the book , have a web browser on the page 
[unconfirmed errata](http://www.oreilly.com/catalog/errataunconfirmed.csp?isbn=9780596520847)
although sometimes the readers complain about things that have been fixed , or they just state things wrong!

### CHAPTER 3

Exercise 3-3
The solution of the book is a very simplistic one. 

`SELECT DISTINCT open_emp_id FROM account ;`

Here is something better 

`SELECT DISTINCT employee.emp_id,employee.fname,employee.lname,employee.title FROM account INNER JOIN employee ON employee.emp_id = account.open_emp_id ;`