## Important Decisions
Businesses wishing to integrate Binacle.Net will need to make some important decisions beforehand.

### The Bin Set
Choosing the set of bins is a critical decision to make before integrating Binacle.Net. 
Fortunately, this choice is flexible and can be changed. 
Consider the following options based on your business needs and operational scale.


#### Option 1: Using the Final Bin Destination Dimensions
With this option, you use the dimensions of the final lockers for your bins. Then you can call the Api to determine which one of the lockers will fit all of the items in an order.

**Advantages:**
- **Maximizes:** Space Utilization: Fully utilizes the available locker space.
- **Flexibility:** Accommodates a variety of item sizes and shapes.
- **Adaptability:** Easily adjustable if locker dimensions change.

**Disadvantages:**
- **Complex Management:** Requires tracking each provider's bin set separately.
- **Integration Complexity:** Each provider may need to be a distinct checkout option, complicating integration.
- **Increased Overhead:** Managing multiple bin dimensions can increase administrative and logistical overhead.

**Ideal For:**
- Small businesses without a standardized packaging system.
- Businesses that prioritize maximizing space usage and flexibility.

#### Option 2: Using Your Own Packaging Boxes as Bins
With this option, you commit to a set of boxes and you will have to manually assign the correct locker for each box, typically fitting only one box per locker. Then you can call the Api to determine which one of your predefined boxes will fit all of the items in an order.

**Advantages:**
- **Standardized Packing:** Reduces packing time and errors with a consistent set of box sizes.
- **Simplified Inventory Management:** Easier to manage inventory with standardized boxes.
- **Uniformity:** Boxes can be designed to fit into lockers from multiple providers.
- **Cost Efficiency:** Potentially reduces costs through bulk purchasing and streamlined logistics.

**Disadvantages:**
- **Limited Space Utilization:** May not fully utilize locker space if box sizes do not match locker dimensions perfectly.
- **Reduced Flexibility:** Less adaptable to varying item sizes and shapes.
- **Manual Assignment:** Requires manual assignment of lockers, increasing initial integration labor.

**Ideal For:**
- Large businesses with or aiming for a standardized packaging procedure.
- Businesses looking to streamline operations and reduce packing complexity.

#### Additional Considerations
When deciding on your bin set, also consider the following:

1. **Unit of Measurement:** Binacle.Net assumes the use of centimeters by default, but it can work with any unit of measurement as long as the unit is expressed as a valid integer.
2. **Consistent Dimensions:** Ensure that all product measurements in your backend are accurate and consistent. Binacle.Net does not handle irregular shapes, so you must provide dimensions for items as if they are rectangular prisms (3D rectangles).
3. **Scalability:** Ensure that your bin selection strategy can scale with your business growth. As order volumes increase, the efficiency of your packing and shipping processes will become more critical.
4. **Cost Efficiency:** Evaluate the cost implications of each option. Standardizing boxes may reduce costs in the long run through bulk purchasing and simplified logistics.

By carefully weighing these factors and making informed decisions, you can optimize your use of Binacle.Net and enhance your overall logistics strategy.

