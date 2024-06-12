This is potentially the most important and labor-intensive procedure you will face when integrating with Binacle.Net.


## Measurement Unit
Binacle.Net assumes the unit of measurement is centimeters by default. However, it can work with any unit of measurement as long as the unit is an integer and follows the same principles. While it is technically possible to use other units, it is advisable to stick with centimeters to avoid unnecessary complications.


## Consistent Dimensions
Ensure that all product measurements in your backend are accurate and consistent. Binacle.Net does not handle irregular shapes, so you must provide dimensions for items as if they are rectangular prisms (3D rectangles).


## Conversion Considerations
If your existing measurements are in a unit other than centimeters, it is advisable to perform a conversion to centimeters. This can be done by storing the converted measurements or by converting them on the fly, for example, if your measurements are in millimeters.


## Weight Considerations
Binacle.Net does not handle weight, but some locker providers may have weight limits for each locker, either based on the locker size or its location. Be sure to keep the following in mind:

- Check the weight limits specified by your locker providers.
- Ensure that your backend system includes weight information for all products.
- Implement logic to prevent the selection of lockers that cannot handle the total weight of the order.
- Communicate any weight-related restrictions or conditions to users during the checkout process to avoid confusion and ensure compliance with locker provider requirements.


## Additional Tips
- **Accuracy:** Double-check the accuracy of your measurements to ensure optimal packing efficiency and avoid errors in bin selection.
- **Automation:** Consider automating the measurement conversion process to maintain consistency and reduce manual workload.
 - **Standardization:** Standardize the measurement input process across your inventory management system to prevent discrepancies and ensure uniform data entry.
- **Use Maximum Measurements:** When measuring items, use the maximum dimensions to account for any slight variations or irregularities. This helps avoid fitting errors and ensures all items will fit into the selected bins correctly.

By paying close attention to these details, you can ensure a smooth integration with Binacle.Net and maximize the efficiency of your packing and shipping operations.
