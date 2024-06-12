
Businesses wishing to integrate Binacle.Net will need to make some important decisions beforehand.


## Contents
1. [The Bin Set](#the-bin-set)
    1. [Option 1: Using the Final Bin Destination Dimensions](#option-1-using-the-final-bin-destination-dimensions)
    2. [Option 2: Using Your Own Packaging Boxes as Bins](#option-2-using-your-own-packaging-boxes-as-bins)
    3. [Additional Considerations](#additional-considerations)
2. [Dimensions and Unit of measurement](#dimensions-and-unit-of-measurement)
    1. [Measurement Unit](#measurement-unit)
    2. [Consistent Dimensions](#consistent-dimensions)
    3. [Conversion Considerations](#conversion-considerations)
    4. [Additional Tips](#additional-tips)

## The Bin Set
Choosing the set of bins is a critical decision to make before integrating Binacle.Net. 
Fortunately, this choice is flexible and can be changed. 
Consider the following options based on your business needs and operational scale.


### Option 1: Using the Final Bin Destination Dimensions
With this option, you use the dimensions of the final lockers for your bins. Then you can call the Api to determine which one of the lockers will fit all of the items in an order.

**Advantages:**
- **Maximizes Space Utilization:** Fully utilizes the available locker space.
- **Adaptability:** Easily adjustable if provider's locker dimensions change.

**Disadvantages:**
- **Complex Management:** Requires tracking each provider's bin set separately.
- **Integration Complexity:** Each provider may need to be a distinct checkout option, complicating integration.
- **Increased Overhead:** Managing multiple bin dimensions can increase administrative and logistical overhead.

**Ideal For:**
- Small businesses without a standardized packaging system.
- Businesses that prioritize maximizing space usage and flexibility.

### Option 2: Using Your Own Packaging Boxes as Bins
With this option, you commit to a set of boxes and you will have to manually assign the correct locker for each box, typically fitting only one box per locker. Then you can call the Api to determine which one of your predefined boxes will fit all of the items in an order.

**Advantages:**
- **Standardized Packing:** Reduces packing time and errors with a consistent set of box sizes.
- **Simplified Inventory Management:** Easier to manage inventory with standardized boxes.
- **Uniformity:** Boxes can be ordered to fit into lockers from multiple providers.
- **Cost Efficiency:** Potentially reduces costs through bulk purchasing and streamlined logistics.

**Disadvantages:**
- **Limited Space Utilization:** May not fully utilize locker space if box sizes do not match locker dimensions perfectly.
- **Manual Assignment:** Requires manual assignment of lockers, increasing initial integration labor.

**Ideal For:**
- Large businesses with or aiming for a standardized packaging procedure.
- Businesses looking to streamline operations and reduce packing complexity.

### Additional Considerations
When deciding on your bin set, also consider the following:

1. **Customer Experience:** The speed and accuracy of order fulfillment can impact customer satisfaction. Choose a bin set that will enable you business to provide timely and precise delivery.
2. **Scalability:** Ensure that your bin selection strategy can scale with your business growth. As order volumes increase, the efficiency of your packing and shipping processes will become more critical.
3. **Cost Efficiency:** Evaluate the cost implications of each option. Standardizing boxes may reduce costs in the long run through bulk purchasing and simplified logistics.
4. **Sustainability:** Consider the environmental impact of your packaging choices. Opt for eco-friendly materials and efficient packing methods to reduce waste.

By carefully weighing these factors and making informed decisions, you can optimize your use of Binacle.Net and enhance your overall logistics strategy.


## Dimensions and Unit of Measurement
This is potentially the most important and labor-intensive procedure you will face when integrating with Binacle.Net.

### Measurement Unit
Binacle.Net assumes the unit of measurement is centimeters by default. However, it can work with any unit of measurement as long as the unit is an integer and follows the same principles. While it is technically possible to use other units, it is advisable to stick with centimeters to avoid unnecessary complications.

### Consistent Dimensions
Ensure that all product measurements in your backend are accurate and consistent. Binacle.Net does not handle irregular shapes, so you must provide dimensions for items as if they are rectangular prisms (3D rectangles).

### Conversion Considerations
If your existing measurements are in a unit other than centimeters, it is advisable to perform a conversion to centimeters. This can be done by storing the converted measurements or by converting them on the fly, for example, if your measurements are in millimeters.

### Additional Tips
- **Accuracy:** Double-check the accuracy of your measurements to ensure optimal packing efficiency and avoid errors in bin selection.
- **Automation:** Consider automating the measurement conversion process to maintain consistency and reduce manual workload.
 - **Standardization:** Standardize the measurement input process across your inventory management system to prevent discrepancies and ensure uniform data entry.
- **Use Maximum Measurements:** When measuring items, use the maximum dimensions to account for any slight variations or irregularities. This helps avoid fitting errors and ensures all items will fit into the selected bins correctly.

By paying close attention to these details, you can ensure a smooth integration with Binacle.Net and maximize the efficiency of your packing and shipping operations.


## Typical Implementation
Integrating Binacle.Net requires custom development or creating a module within your backend system. Here’s a typical implementation process in more detail:

1. Set Up Binacle.Net:
    - Start by setting up an instance of Binacle.Net in your system. This involves configuring the API endpoints and ensuring secure communication between your backend and Binacle.Net.
    - Configure Bin Sets: Customize your bin set according to your packaging requirements. Refer to the guide on [Customizing Presets](Customizing-Presets) for detailed instructions on configuring your bins. This step includes defining the dimensions and capacities of the bins you'll be using.

2. Add Locker Shipping Provider:
    - Integration: Integrate the locker shipping provider into your checkout process. This could involve using APIs provided by the shipping service to offer locker delivery options.
    - UI/UX Design: Ensure the shipping option is clearly presented to users at checkout, with appropriate messaging about availability and conditions for using locker shipping.

3. Import Product Dimensions:
    - Data Management: Import and manage product dimensions in your backend system. Ensure that dimensions are accurate and consistently formatted as 3D rectangles (length, width, height).
    - Automation: Automate the measurement entry process to minimize errors and maintain consistency across your inventory.

4. Call Binacle.Net at Checkout:
    - API Call: When a user visits the checkout page, make an API call to Binacle.Net with the dimensions of the items in the cart. This call will determine if the items fit into the available bins.
    - Response Handling: Based on the response from Binacle.Net, enable or disable the locker shipping option. If the items do not fit into the bins, disable the locker option and provide alternative shipping methods.

5. Store the Response:
   - Data Storage: Optionally, store the response from Binacle.Net. This can include details about which bins were selected and their capacities.
   - Final Shipping Decision: Use the stored information during checkout completion to finalize the locker assignment. This ensures that the correct locker is reserved and ready for the shipment.
   - Order Confirmation: Include the locker assignment details in the order confirmation sent to the customer, ensuring they are informed about the delivery method and locker location.


Example Workflow
User Adds Items to Cart:

User selects items and adds them to their shopping cart.
The backend system retrieves the dimensions of the selected items.
User Proceeds to Checkout:

The user proceeds to the checkout page.
An API call is made to Binacle.Net with the item dimensions to determine the appropriate bin.
Binacle.Net Response:

Binacle.Net evaluates the items and returns a response indicating whether the items fit into the available bins.
If items fit, the locker shipping option is enabled; if not, it is disabled.
Checkout Completion:

The user completes the checkout process.
The stored response from Binacle.Net is used to finalize the locker assignment.
An order confirmation is sent to the customer with locker details.
Additional Tips
Error Handling: Implement robust error handling to manage cases where Binacle.Net might be temporarily unavailable or returns unexpected results.
User Communication: Clearly communicate any limitations or conditions related to locker shipping to users during the checkout process.
Performance Optimization: Optimize the performance of API calls to Binacle.Net to ensure a smooth and responsive checkout experience for users.
By following these steps and incorporating these tips, you can effectively integrate Binacle.Net into your system, providing a streamlined and efficient shipping process that enhances customer satisfaction.