Thanks for submitting your Bank Tech Test. Here is some feedback:<br>
Your code has been a delight to review, Kayleigh, very well done! I am awarding you a pass due to some really excellent work here. <br>

There is one point only, in my opinion, on which a very cautious reviewer may decide not to pass this work:
Your transaction class allows access to its state, without any validation at all. This is risky given the sensitive nature of bank account balances. However, due to the weight of all of the other evidence in your submission, I am awarding you a pass, with that caution to be aware of in future.<br>

Please also consider the following:<br>

- Your documentation is spot-on: everything works exactly as expected. Very well done for providing clear installation, tests and process.<br>
- Design considerations mentioning database for future use and overdraft possibility shows careful planning.<br>
- Very good, clear diagram.<br>
- The layout of your files is excellent and very clear and minimal.<br>

Some minor suggestions:<br>
- It is probably better to exclude $ from the instructions though - so that if the lines of instruction are copied and pasted the $ does not cause a fail on the command line.
- What does "conf.return_format="" mean in the example? Would the example work without it? It would be better to document this for clarity.
- The graphic example is useful, but also would be useful to perhaps have in a file, or instructions as statements that could easily be copied and pasted from github.
- Also there is a very minor typo in the user stories. It's minor but a pendantic reviewer may take any mistake in the README.md file as a sign of poor attention to detail. Please be as accurate as possible!
- In explaining your design your refer to sub-classes more than once. Technically this is incorrect as you do not appear to be using inheritance in your code. Please be careful about such technical terminology, especially in matters such as the difference between collaboration / inheritance.
- Generally speaking your unit and integration tests are very well-written, and comprehensive in coverage. The following is a small suggestion:
- In naming the tests, it is better to refer to the problem domain rather than implementation, e.g.
in account_spec.rb
instead of
it 'initially returns an empty array of transactions' do
perhaps
it 'creates an account containing no transactions' do <br>

I hope the above helps you in future work. 