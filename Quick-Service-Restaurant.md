# Quick Service Restaurant

The Quick Service Restaurant model of operations provides the features a Quick Service restaurant needs.

 - counter terminals for inside sales
 - up to two (2) drive thru lanes with one or two windows for order taking, money taking, and order delivery
 - up to eight (8) kitchen printers
 - Order Entry Prompting to assist operators with interacting with the customer
 - twenty (20) different tenders and twenty (20) different totals
 - auto populate windows with PLUs based on PLU characteristics
 - six different item discounts and six different transaction discounts
 - up to 20 condiments or additions attached to a PLU in the transaction to provide item customization
 - automatic coupons determined by PLUs in a transaction

The purpose of the Quick Service Restaurant parameters is to support three different restaurant configurations
 - counter terminals only
 - one or two drive thrus only
 - both counter terminals and one or two drive thrus

Transactions are expected to be PLUs from a menu composed of a small number of items which have a large number of combinations including condiments and additions/subtractions of various kinds.

### Menu items and transactions

For example a major part of the menu is various ways of serving the same basic hamburger and the same basic chicken sandwich. The customer is able to choose from various condiments to personify the basic sandwich. Some condiments such as lettuce or ketchup or onions are free of charge and others such as slice of cheese or tomato have an additional charge. The customer can choose to add fries, which come in various sizes, and drinks, again in various sizes.

The Order Entry Prompting feature can assist the operator in ringing up the meal with the program presenting a list of condiments to choose from once the hamburger is rung up and then prompting for the sides such as fries or onion rings or side salad and then for the drink.

The Automatic coupons feature will review the transaction for PLUs when a total key is pressed to determine if any combinations of the items in the transaction are eligible for an additional discount.