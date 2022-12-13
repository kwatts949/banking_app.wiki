### Breaking down the User Stories.

#### I want to have a bank account.
* Users should be able to create a new Account object.
* Users should be able to perform basic account functions via the account class.
* Will need to store a list of transactions.
* This will be the main class.

Class: Account

Possible methods: \
account.deposit \
account.withdraw \
account.print_statement

#### I want to print my bank account balance.
* This will be a sub-class, responsible for formatting the transactions into a statement.
* Acquires transactions from Account class.

Class: Statement

Possible methods: \
statement.display \
statement.print_header

#### I want to make a withdrawal from my bank account.
* Users can create a withdrawal transaction object.
* This will be a sub-class with few methods, responsible for storing the transaction details.
* Will take date and amount as arguments to satisfy spec requirements. 

Class: Transaction

Possible methods: \
transaction.amount \
transaction.date

#### I want to make a deposit into my bank account.
As above

Class: Transaction

### Design considerations
* Date is hard-coded at present to satisfy the specification but could use Time.now().
* Separation of classes allows possibilty of database usage in future.
* No overdraft limit was given in the spec, so it is possible to record withdrawals which take the balance < 0. This could be changed simply by implementing an if statement within the account.withdraw method.