# PLU data

PLU data is the data that describes the items or services for sale through the point of sale. PLUs are created to give each item a unique and individual PLU number or identifier along with the information about the PLU such as price.

GenPOS provides a number of different PLU characteristics to provide flexibility in using PLUs and what happens when the PLU is rung up:
 - different pricing alternatives: (1) preset pricing, (2) adjective pricing, (3) open pricing
 - different adjective groups each group allowing several variations each with its own pricing such as small, medium, or large
 - what tax totals are affected
 - what item discount totals are affected
 - which kitchen printers should be used
 - age restrictions and/or day restrictions for selling the product
 - whether the PLU is scalable or not
 - which department the PLU is assigned to
 - Order Entry Prompt table number and group number
 - linked PLU allowing a second PLU to be associated with a PLU that is automatically rung up as well
 - bonus total index

The number or numeric identifier for a PLU must be unique for each PLU. The numeric identifier may be the same identifier as a manufacturer assigned barcode or it may be just an arbitrary number. How the PLU number is created depends on the application of the point of sale. A retail store that uses barcodes for most of the items sold will use the manufacturer's barcode for the PLU number. A family owned restaurant will have their own PLU numbering scheme which determines the PLU number assigned to each menu item.

A **Scalable PLU** is a PLU for an item sold by weight. For some items sold by weight such as salads in a cafeteria line, the items are sold in a container and when the item in the container is weighed, the weight of the container or tare must be subtracted from the total weight in order to calculate the actual weight of the item. GenPOS allows for a PLU or department to have a tare index into the tare table containing a list of tare weights. This allows for a scalable PLU to automatically have its container weight automatically deducted from the weight reported by the scale.

A **Condiment PLU** is a PLU intended to be added to another PLU as a topping or condiment. A typical condiment PLU would be a cheese slice PLU or a tomato slice PLU that can be added to a hamburger PLU. These are optional PLUs added to a PLU to allow a person to customize an item. GenPOS allows condiment PLUs to have a price which is added to the price of the base PLU to calculate the total item price.

A restriction such as **Age Restriction** or **Day Restriction** is used to prohibit the sale of a PLU to people beneath a particular age or to prohibit the sale of a PLU on particular days of the week. For example alcoholic drinks or tobacco products may be prohibited for sale to anyone under 18 years of age. The sale of alcoholic drinks may be prohibited on Sunday or it may be that particular items are only sold for lunch on Friday and is prohibited from being sold the rest of the week.

**Kitchen printing** is intended to provide receipts of food items to the kitchen for preparation. GenPOS supports multiple kitchen printers and PLUs can be directed to print only on designated kitchen printers or none at all. This allows a food order to be divided up and delivered to multiple areas such as one area of the kitchen for side items, a second for grilling the meat, and a third for the wine from the bar area. However while it's called kitchen printing, GenPOS will route particular PLUs to particular printers and what those PLUs are or whether the printers are located in a kitchen or in a warehouse area stocked with car parts is the same.

A **linked PLU** is included in the transaction along side of the PLU rung up which links to the linked PLU. The purpose of this is to provide a second PLU with the first whenever the first is rung up. An example would be to automatically include a container for an item or a side dish with an item.

The **Order Entry Prompt** functionality provides a way to create a sequence of prompts to the point of sale operator to guide them through creating a transaction item with side dishes and/or condiments. A PLU specifies the OEP Table row number which contains the sequence of prompts. Each OEP Table column entry in the table row contains either an OEP Group number or an OEP command. A column entry that contains an OEP Group number triggers the display of a window containing a list of PLUs with the specified OEP Group number. An OEP command configures how the list in the window processes item choices such as only a single item to be chosen or multiple items to be chosen.

A **bonus total index** indicates which of the 100 different bonus totals are affected by the PLU being rung up. This may be used to measure how many of a particular item were sold by each operator or wait staff.

## Notes on barcodes

[Barcodes](https://en.wikipedia.org/wiki/Barcode) are a fundamental labeling system used in retail sales. There are several types of barcodes, 1D and 2D symbols, and multiple variations within each type. Europe and the United States have slightly different standards however an effort has been made to provide compatibility between European and US barcode standards.

The most well known version of the barcode is the Universal Product Code or UPC which was introduced in the 1960s. The most common two types of UPC barcodes are UPC-A and the shorter UPC-E. The difference between the two is the format of the barcode and the number of digits. Both types of UPC specify two fields, the manufacturer identifier and the product identifier however the UPC-E uses a compressed format of the UPC-A in order to reduce the size of the barcode symbol. The UPC-A barcode is used in grocery stores while the UPC-E barcode used in convenience stores with single serve containers.
 - [UPC-A](http://www.onbarcode.com/upc_a/)  0 29000 07650 1    16 oz Planters Dry Roasted Peanuts Lightly salted
 - [UPC-E](http://www.onbarcode.com/upc_e/)  1215704            Aquafina bottled water 1L

### See also
 - [The History of the Bar Code](https://www.smithsonianmag.com/innovation/history-bar-code-180956704/)


# Department data

A department is a way of grouping multiple PLUs. A grocery store may have several departments such as a deli department or a dairy department or a butcher department. A retail shop may have several departments such as clothing department, housewares department, or a pet supplies department.

GenPOS accumulates departmental totals using the department number assigned to a PLU when the PLU is rung up.

Much of the departmental data corresponds to PLU data:
 - different adjective groups each group allowing several variations each with its own pricing such as small, medium, or large
 - what tax totals are affected
 - what item discount totals are affected
 - which kitchen printers should be used
 - age restrictions for the product
 - whether the department is scalable or not
 - bonus total index

A PLU can be marked to use the departmental settings rather than its own specific settings. This allows the PLUs grouped by a department to all use the same settings.