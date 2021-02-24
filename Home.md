## Open GeneralPOS (GenPOS) Point of Sale

GeneralPOS is a point of sale application that has the flexibility to be used in three different industries:
 - Quick Service Restaurants with support for up to two drive thru lanes with one or two windows
 - Table Service Restaurants with support for kitchen printers, splitting checks, recall of checks
 - Retail Store with support for scanners and scales

GenPOS software suite is composed of the terminal software which runs in an x86 Windows computer and the provisioning
utilities which provide a screen designer utility (Layout Manager) and a parameter designer utility (Parameter Entry Program or PEP).
The suite also contains a remote management utility used for reports and End of Day processing.

The flexibility of GenPOS comes from the large number of parameters that govern the behavior of the point of sale
terminal application. These parameters allow for the GenPOS terminal application to display very different screen
layouts with mnemonics in most languages, European or Asian, with various printed receipt formats and flexible tax
settings. PLU pricing is flexible with adjective PLUs, condiments, and open PLUs along with coupons and both item
discounts and transaction discounts.

There are a number of operation reports to allow viewing sales data by operator or by terminal or by department or
by PLU. Hourly sales data collection is also available.

Screen layouts are flexible with windows and buttons. Windows and buttons can be assigned to specific groups of
operators so as to limit particular actions to specific employees. Help text and directions can be added to windows
to remind operators as to procedures. Macros allow procedures to be automated and special features such as Order Entry
Prompting allows for procedures which step the operator through a series of questions such as asking the customer
about side dishes to accompany an entre.

## User interface design

User interface design has a variety of controls such as windows and buttons.

Windows are sized in increments of 15 pixels allowing for a wide variety of sizes. Window colors are based on the Windows API allowing a selection of any RGB specified color. Windows and their contents may be popup windows which are dismissed

Buttons in windows have a variety of sizes, colors, text fonts, icons (bitmaps or jpeg images), and shapes (oval, rectangular, square, rounded corners).

## Features

### Discounts and surcharges

There are several different kinds of discounts and surcharges available. The first two are item discounts/surcharges, which are applied to individual items in the transaction, and transaction discounts/surcharges, which are applied to the entire transaction before tendering. Coupons are another type of discount also available.

Coupons may be physical bar code type coupons that are scanned or electronic coupons stored in the terminal's data and provide a discount. The Auto Coupons feature allows for coupons appropriate for the items in a transaction to be automatically determined. Coupons can only provide a discount and can't be used for surcharges.

Discounts and surcharges may be specified as either a percentage or as an actual amount.

Item discounts are available and PLUs have an attribute that indicates whether any particular item discount can be used with the PLU. This allows for some PLUs to allow one or more item discounts and other PLUs to disallow any item discount.

Transaction discounts are available for the entire transaction before tender. The transaction discount calculation includes only PLUs that are designated for the transaction discount.

### Order Entry Prompting

The Order Entry Prompting feature (OEP) provides a mechanism to guide an operator through a complex item ordering procedure. When a PLU for an item indicates to use the Order Entry Prompting feature this begins a procedure which prompts the operator to request additional PLUs to customize the item being ordered. OEP may be used to prompt for toppings on a pizza or condiments on a sandwich or side dishes for an entre.

OEP uses one or more windows populated with buttons during the procedure and each window may be in different colors and sizes along with the buttons displayed in the windows. Should a step in the OEP procedure require the display of more PLUs than can fit in the window then the software will display as many as will fit and allow the operator to page through the options back and forth.

Each window can be set to allow only one selection or multiple selections. The operator may also choose to skip the step in the procedure to the next step and not chose any selection.