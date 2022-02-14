We would like to provide our sales team a way to customize warehousing storage pricing for our customers.
Requirements

* The flat fee for storing a single item is $20.
* Customer A will receive a 10% discount.
* Customer B stores large items, and will be charged at $1 per square foot.
* Customer C is to be charged 5% of the value of the item being stored.
* Client D would like a 5% discount for the first 100 items stored, 10% discount for the next 100, and 15% when they store over 200 items, and be charged at $2 per square foot.

**Bonus**
We want our sales team to be able to add any criteria without deploying any new code. For example, another customer could receive a flat $200 discount when their monthly bill reaches $400.
Task

Implement an API which allows us to create custom pricing for each of our customers given the conditions above.
Write an endpoint which will quote any customer with the expected price given n storage items.