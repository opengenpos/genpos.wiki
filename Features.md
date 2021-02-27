# Major features and applications

## Discounts and surcharges

There are several different kinds of discounts and surcharges available. The first two are item discounts/surcharges, which are applied to individual items in the transaction, and transaction discounts/surcharges, which are applied to the entire transaction before tendering. Coupons are another type of discount also available.

Coupons may be physical bar code type coupons that are scanned or electronic coupons stored in the terminal's data and provide a discount. The Auto Coupons feature allows for coupons appropriate for the items in a transaction to be automatically determined. Coupons can only provide a discount and can't be used for surcharges.

Discounts and surcharges may be specified as either a percentage or as an actual amount.

Item discounts are available and PLUs have an attribute that indicates whether any particular item discount can be used with the PLU. This allows for some PLUs to allow one or more item discounts and other PLUs to disallow any item discount.

Transaction discounts are available for the entire transaction before tender. The transaction discount calculation includes only PLUs that are designated for the transaction discount.

## Order Entry Prompting

The Order Entry Prompting feature (OEP) provides a mechanism to guide an operator through a complex item ordering procedure. When a PLU for an item indicates to use the Order Entry Prompting feature this begins a procedure which prompts the operator to request additional PLUs to customize the item being ordered. OEP may be used to prompt for toppings on a pizza or condiments on a sandwich or side dishes for an entre.

OEP uses one or more windows populated with buttons during the procedure and each window may be in different colors and sizes along with the buttons displayed in the windows. Should a step in the OEP procedure require the display of more PLUs than can fit in the window then the software will display as many as will fit and allow the operator to page through the options back and forth.

Each window can be set to allow only one selection or multiple selections. The operator may also choose to skip the step in the procedure to the next step and not chose any selection.