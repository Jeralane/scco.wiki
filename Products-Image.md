Products Image module allows you add an icon for products. This module enriches user interfaces and may help identifying products based on icons.

## Data
The information in this module are kept in the `image_products` table. The following describe the columns:
* `ID` - unique identifier
* `ProductCode` - Account Code
* `Image` - the image (png, bmp, jpg) that will be used as icon for this product

## User Interface
The Products Image Form allows you to manage `image_products` records. This form is accessible via [Initial Setup](https://github.com/Jeralane/scco/wiki/Initial-Setup)

### Search Box
Allows you to filter items displayed in the Products List by entering the Account Code

### Products List
Display the list of records in the `image_products` table. Each item shows a product icon, code and name

### Add button
Loads the Add Product Form which allows you to validate a new product by entering its account code.

### Edit button
Loads the Edit Product Form which allows you to update the icon by clicking the Find Image button and selecting an image.

### Delete button
Allows you to delete the selected item in the list.