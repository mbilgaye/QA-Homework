# Home work: Requirements

## The assignment

****Write down which critical questions you can ask as a tester. Think of at least 3 questions per new feature. In the next session we will discuss these questions; after this you will receive the details of the requirements. 

## **The software**

You will test a webshop, which can be found here: https://grocerymate.masterschool.com/

The webshop has the following basic functionalities:

- Register and login functionality
- Searching for products, sorting on price, categories of products
- Add products to favorites
- Add products to basket
- Check-out process: billing and sending information in a form, choose payment method. Calculation of costs (calculate total price)

**You are going to test the new developed features. The new features are written below.**

## New features

### **1. Product Rating System**

**Requirement:** Users should be able to rate products with a 5-star system and have the option to add written feedback.

### **2. Age Verification for Alcoholic Products**

**Requirement:** Alcoholic products require age verification. A modal should appear when navigating to the alcoholic products category asking if the user is 18+. Users must input their age before accessing the alcoholic products.

### **3. Shipping Cost Changes**

**Requirement:** Free shipping for orders above a certain amount. Orders below this amount will incur a shipping fee.








# Solution
## 1.	Product Rating System
### Requirement: Users can rate products with a 5-star system and add written feedback.

### Questions:
________________________________________

**i.	Who is allowed to rate a product?**

•	Only logged-in users?

•	Only users who purchased the product?

•	Can a user rate the same product more than once?

**ii.	How are ratings calculated and displayed?**

•	Is the average rating updated in real time?

•	How many decimal places are shown?

•	Are old ratings recalculated if a review is edited or deleted?

**iii.	What validation rules apply to written feedback?**

•	Is the comment mandatory or optional?

•	Do upper and lower character limit exists?

•	Is inappropriate language filtered or moderated?

________________________________________

**2.	Age Verification for Alcoholic Products**

**Requirement: A modal asks users if they are 18+ before accessing alcoholic products.**
**Questions:**

**i.	How is age verification enforced?**

•	Is it a simple “Yes/No” confirmation or an actual age/date input?

•	Is the age checked only once or every time the category is accessed?


**ii.	What happens if the user is under 18?**

•	Is access permanently blocked or only for the session?

•	Is a message shown explaining the restriction?

**iii.	How is age verification stored and reused?**

•	Is the result saved in the user profile, cookies, or session storage?

•	What happens if the user logs out, clears cookies, or switches devices?
________________________________________

**3.	Shipping Cost Changes**

**Requirement: Free shipping above a certain order amount; otherwise, a shipping fee applies.**

**Questions:**

**i.	What is the exact free shipping threshold?**

•	Is it inclusive or exclusive (e.g., free at exactly €50 or only above €50)?

•	Is the threshold configurable?


**ii.	How and where is the shipping cost shown?**

•	Is it available in the basket before checkout?

•	Is it recalculated dynamically when the items are added or removed?

**iii.	How do edge cases affect shipping cost calculation?**

•	What happens with discounts, coupons, or refunds?

•	Is shipping recalculated if the total drops below the threshold after a change?


