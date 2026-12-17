# Decision Log

## Project: PS-002 – Order, Promotion and Returns Engine

**Team ID:** T047  
**Section:** CSDS B

### Team Members

- Vasalli Goutami – 1AT24CD095
- Vishal U – 1AT24CD097

---

## 1. Technology Selection

**Decision:** Python and SQLite were selected for implementation.

**Reason:** Python provides a simple and modular way to implement business logic, while SQLite provides lightweight relational database storage without requiring a separate database server.

## 2. Command-Based Application

**Decision:** The project was implemented as a command/script-based application instead of developing a graphical user interface.

**Reason:** This allowed us to focus on implementing and testing the core e-commerce business rules, including cart management, discounts, checkout, orders and returns.

## 3. Database Design

**Decision:** Separate database tables were used for products, customers, carts, cart items, stock reservations, promotions, orders, order items and returns.

**Reason:** Separating the entities improves data organization, reduces duplication and makes database operations easier to maintain.

## 4. Stock Reservation

**Decision:** Stock is reserved when products are added to the cart and released when items are removed or reservations expire.

**Reason:** This helps prevent multiple customers from purchasing the same available stock and keeps inventory consistent.

## 5. Cart Expiry

**Decision:** A 30-minute inactivity period was used for cart reservation expiry.

**Reason:** This prevents unused carts from holding inventory indefinitely and makes expired stock available again.

## 6. Discount Priority

**Decision:** Discounts are calculated in a defined sequence: category discount, coupon discount and bank discount. The eligible PRIME customer electronics benefit is applied after the bank discount.

**Reason:** Applying discounts in a consistent order avoids incorrect calculations and makes discount handling predictable.

## 7. Promotion Eligibility and Restrictions

**Decision:** Promotion rules include minimum order values, maximum discount limits, eligible categories and restrictions on sale items. One coupon is permitted per order.

The implementation also checks coupon eligibility after category discounts and applies a maximum discount ceiling of 70% per order line.

**Reason:** These restrictions help enforce promotion conditions, prevent invalid coupon usage and avoid excessive discounts.

## 8. PRIME Customer Benefits

**Decision:** A special 5% discount was implemented for eligible electronics purchases by PRIME customers, subject to a maximum discount of ₹1,000.

**Reason:** This provides additional benefits to PRIME customers while maintaining a defined discount limit.

## 9. BOGO Promotion

**Decision:** A Buy One Get One (BOGO) promotion was implemented with corresponding discount handling during return calculations.

**Reason:** This supports quantity-based promotions and helps ensure accurate refund calculations when promotional items are returned.

## 10. GST Calculation

**Decision:** GST is calculated based on the customer's state in relation to the business location.

- Intra-state transactions use CGST and SGST.
- Inter-state transactions use IGST.

**Reason:** This ensures that tax calculations follow the applicable transaction type.

## 11. Order Lifecycle

**Decision:** Orders follow defined status transitions:

CREATED → CONFIRMED → PACKED → SHIPPED → DELIVERED

Cancellation is handled separately.

**Reason:** A controlled lifecycle helps maintain consistency and prevents invalid order status changes.

## 12. Returns and Refunds

**Decision:** The system supports full and partial returns, with refund calculations accounting for applicable discounts.

**Reason:** This ensures that customers receive refunds based on the actual value of returned items rather than the original undiscounted price.

## 13. Automated Testing

**Decision:** Pytest was selected for automated testing.

**Reason:** Automated tests help verify important business rules, including discounts, GST calculations, shipping charges and BOGO promotions.

---

## Conclusion

These decisions were made to create a modular, reliable and maintainable e-commerce order management system. The implementation focuses on accurate business-rule handling, inventory management, promotion calculations, order processing and customer returns.
