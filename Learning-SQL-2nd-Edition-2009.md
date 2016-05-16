When studying the book , have a web browser on the page 
[unconfirmed errata](http://www.oreilly.com/catalog/errataunconfirmed.csp?isbn=9780596520847)
although sometimes the readers complain about things that have been fixed , or they just state things wrong!

## CHAPTER 2
#### SQL Examples 
page 10 
The example given uses aliases that is too much at this point for a beginner but also has some inconsistency
when the reader uses the Figure 1-3 on page 4. So here is my version that really helps the reader at this point
to get a good idea of what is going on

`SELECT Transaction.txn_id, Transaction.txn_type_cd, Transaction.date, Transaction.amount
FROM Customer 
 INNER JOIN Account  ON Customer.cust_id = Account.cust_id
 INNER JOIN Product  ON Product.product_cd = Account.product_cd
 INNER JOIN Transaction  ON Transaction.account_id = Account.account_id
WHERE Customer.fname = 'George' AND Customer.lname = 'Blake' AND Product.name = 'Checking';`

Similarly the example at the top of page 11 should be 

`SELECT Transaction.txn_id, Transaction.txn_type_cd, Transaction.date, Transaction.amount
FROM Account 
    INNER JOIN Transaction  ON Transaction.account_id = Account.account_id
  WHERE Account.cust_id = 1 AND Account.product_cd = 'CHK';` 

The results are the same for both the above queries and they will look like this 

`|    978 | DBT         | 2004-01-22 |    100 |`

`|    979 | CDT         | 2004-02-05 |     25 |`



## CHAPTER 3

### Exercise 3-3
The solution of the book is a very simplistic one. 

`SELECT DISTINCT open_emp_id FROM account ;`

Here is something better 

`SELECT DISTINCT employee.emp_id,employee.fname,employee.lname,employee.title FROM account INNER JOIN employee ON employee.emp_id = account.open_emp_id ;`

### Exercise 3-4
The solution of the book is not full. Even the readers that have posted in the unconfirmed errata have not provided the last part (as of May 2016).

`SELECT p.product_cd,a.cust_id,a.avail_balance FROM product p INNER JOIN account a ON p.product_cd = a.product_cd WHERE p.product_type_cd = 'ACCOUNT';`

Here is my full solution 

`SELECT p.product_cd,a.cust_id,a.avail_balance FROM product p INNER JOIN account a ON p.product_cd = a.product_cd WHERE p.product_type_cd = 'ACCOUNT' ORDER BY p.product_cd, a.cust_id;`



## CHAPTER 4

### Exercise 4-2 
The book on the solutions of appendix , does not remind the reader of the fact that the expression

`account_id IN (101,103) AND NOT (txn_type_cd = 'DBT' OR amount > 100)`

is equivalent to the 

`account_id IN (101,103) AND (txn_type_cd != 'DBT' AND amount <= 100) ` 

which is easier to follow logically . 