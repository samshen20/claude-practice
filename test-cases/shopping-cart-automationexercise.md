# Shopping Cart Test Cases - https://automationexercise.com/

## Feature: Shopping Cart Management
As a user of the automation exercise e-commerce website
I want to manage items in my shopping cart
So that I can purchase products I'm interested in

---

## Scenario: Add a single product to cart from homepage
Given I am on the homepage "https://automationexercise.com/"
When I click the "Add to cart" button for "Blue Top" product
Then a modal should appear with heading "Added!"
And the modal should display message "Your product has been added to cart."
And the modal should have a "View Cart" link
And the modal should have a "Continue Shopping" button

---

## Scenario: View cart after adding a product
Given I have added "Blue Top" product to my cart
And I see the confirmation modal
When I click the "View Cart" link in the modal
Then I should be redirected to "/view_cart" page
And the page title should be "Automation Exercise - Checkout"
And the cart table should display the following columns: "Item", "Description", "Price", "Quantity", "Total"
And I should see "Blue Top" in the cart
And the product description should show "Women > Tops"
And the price should be "Rs. 500"
And the quantity should be "1"
And the total should be "Rs. 500"
And a delete button should be visible for the product

---

## Scenario: Continue shopping after adding product to cart
Given I have added a product to my cart
And I see the confirmation modal
When I click the "Continue Shopping" button
Then the modal should close
And I should remain on the current page
And I should be able to add more products to cart

---

## Scenario: Add multiple different products to cart from products page
Given I am on the products page "https://automationexercise.com/products"
When I click "Add to cart" for "Blue Top" (Rs. 500)
And I click "View Cart" in the modal
And I navigate back to products page
And I click "Add to cart" for "Men Tshirt" (Rs. 400)
And I click "View Cart" in the modal
Then the cart should contain 2 products
And the first product should be "Blue Top" with price "Rs. 500" and quantity "1"
And the second product should be "Men Tshirt" with price "Rs. 400" and quantity "1"
And the cart total should reflect the sum of all products

---

## Scenario: Add product with custom quantity from product details page
Given I am on the product details page "https://automationexercise.com/product_details/2"
And the product name is "Men Tshirt"
And the default quantity is "1"
When I update the quantity spinbutton to "3"
And I click the "Add to cart" button
And I click "View Cart" in the modal
Then I should see "Men Tshirt" in the cart
And the quantity should be "3"
And the price should be "Rs. 400"
And the total should be "Rs. 1200" (400 x 3)

---

## Scenario: Remove product from cart
Given I have "Blue Top" product in my cart
And I am on the cart page "/view_cart"
When I click the delete button (X icon) for "Blue Top"
Then the "Blue Top" product should be removed from the cart
And the cart should update to reflect the removal
And if no products remain, the cart should indicate it is empty

---

## Scenario: Access empty cart
Given I have no products in my cart
When I navigate to "/view_cart" page
Then the page should load successfully
And the cart should display an empty state or appropriate message

---

## Scenario: Verify cart navigation from header
Given I am on any page of the website
When I click the "Cart" link in the navigation header
Then I should be redirected to "/view_cart" page
And the cart page should display all previously added items

---

## Scenario: Verify product image is clickable in cart
Given I have "Blue Top" product in my cart
And I am on the cart page "/view_cart"
When I click on the product image for "Blue Top"
Then I should be redirected to the product details page for that product

---

## Scenario: Verify product name is clickable in cart
Given I have "Blue Top" product in my cart
And I am on the cart page "/view_cart"
When I click on the product name "Blue Top" link
Then I should be redirected to "/product_details/1" page

---

## Scenario: Add same product multiple times from homepage
Given I am on the homepage
When I click "Add to cart" for "Blue Top"
And I click "Continue Shopping" in the modal
And I click "Add to cart" for "Blue Top" again
And I click "View Cart" in the modal
Then the cart should show "Blue Top" with quantity "2"
And the total for that product should be "Rs. 1000" (500 x 2)

---

## Scenario: Verify "Proceed To Checkout" button is visible
Given I have at least one product in my cart
And I am on the cart page "/view_cart"
Then the "Proceed To Checkout" button should be visible
And the button should be clickable

---

## Scenario: Initiate checkout from cart
Given I have "Blue Top" in my cart
And I am on the cart page "/view_cart"
When I click the "Proceed To Checkout" button
Then the checkout process should be initiated
And I should be prompted to login or register if not authenticated

---

## Scenario: View product details from cart page
Given I have "Men Tshirt" in my cart
And I am on the cart page "/view_cart"
When I click on the product name "Men Tshirt"
Then I should be on the product details page
And I should see product information including:
  - Product name: "Men Tshirt"
  - Category: "Men > Tshirts"
  - Price: "Rs. 400"
  - Availability: "In Stock"
  - Condition: "New"
  - Brand: "H&M"

---

## Scenario: Verify cart displays correct category information
Given I am on the cart page with products added
Then each product should display its category
And the category format should be "CategoryName > SubCategory"
For example: "Women > Tops" or "Men > Tshirts"

---

## Scenario: Add product with maximum quantity
Given I am on a product details page
When I set the quantity to "99" (or maximum allowed)
And I click "Add to cart"
And I navigate to the cart page
Then the product should be added with quantity "99"
And the total should be calculated correctly

---

## Scenario: Verify cart persistence during session
Given I have added "Blue Top" to my cart
And I navigate to the homepage
And I navigate to the products page
When I click "Cart" in the navigation
Then the cart should still contain "Blue Top"
And all cart details should remain unchanged

---

## Scenario: Search and add product to cart
Given I am on the products page "https://automationexercise.com/products"
When I enter "Tshirt" in the search box
And I click the search button
And I add a product from the search results to cart
And I view the cart
Then the searched product should appear in the cart

---

## Scenario: Add product from category filter
Given I am on the products page
When I click on the "Women" category
And I select the "Tops" subcategory
And I add a product from the filtered results to cart
And I view the cart
Then the product should be in the cart
And the category should be "Women > Tops"

---

## Scenario: Add product from brand filter
Given I am on the products page
When I click on a brand filter (e.g., "Polo")
And I add a product from the filtered results to cart
And I view the cart
Then the product should be in the cart
And the brand should match the selected filter

---

## Scenario: Verify cart table structure and headers
Given I am on the cart page with at least one product
Then the cart table should have the following column headers in order:
  - "Item"
  - "Description"
  - "Price"
  - "Quantity"
  - "Total"
And there should be an additional column for the delete action

---

## Scenario: Verify individual product total calculation
Given I have "Men Tshirt" with quantity "3" in my cart
And the unit price is "Rs. 400"
Then the total for that product should display "Rs. 1200"
And the calculation should be accurate (price × quantity)

---

## Scenario: Add product with minimum quantity (1)
Given I am on a product details page
And the quantity is set to "1"
When I click "Add to cart"
And I navigate to the cart page
Then the product should be added with quantity "1"
And the total should equal the unit price

---

## Scenario: Verify cart page breadcrumb navigation
Given I am on the cart page "/view_cart"
Then I should see breadcrumb navigation
And the breadcrumb should show "Home > Shopping Cart"
And the "Home" link should be clickable
And clicking "Home" should navigate to the homepage

---

## Scenario: Verify cart updates immediately after removal
Given I have multiple products in my cart
And the cart shows "n" products
When I remove one product
Then the cart should immediately show "n-1" products
And the page should not require a manual refresh

---

## Scenario: Add out-of-stock product to cart (Negative Test)
Given I am on a product details page for an out-of-stock item
When I attempt to add the product to cart
Then the system should either:
  - Prevent adding the product to cart
  - Display an appropriate error message
  - Indicate the product is unavailable

---

## Scenario: Attempt to add product with zero quantity (Negative Test)
Given I am on a product details page
When I set the quantity to "0"
And I attempt to add the product to cart
Then the system should either:
  - Prevent the quantity from being set to zero
  - Display a validation error
  - Not add the product to the cart

---

## Scenario: Attempt to add product with negative quantity (Negative Test)
Given I am on a product details page
When I attempt to enter a negative value in the quantity field
Then the system should prevent negative input
Or display a validation error

---

## Scenario: Verify cart accessibility from all pages
Given I am on any of the following pages:
  - Homepage
  - Products page
  - Product details page
  - Test Cases page
  - Contact Us page
When I click the "Cart" link in the navigation header
Then I should be able to access the cart page
And the navigation should work consistently across all pages

---

## Scenario: Verify product information accuracy in cart
Given I add "Sleeveless Dress" (Rs. 1000) to my cart from the products page
When I view the cart
Then all product information should match the product listing:
  - Product name should be "Sleeveless Dress"
  - Price should be "Rs. 1000"
  - Category should be accurately displayed
And the product image should be the same as on the product listing

---

## Scenario: Add multiple quantities from product details and verify total
Given I am on the product details page for "Premium Polo T-Shirts" (Rs. 1500)
When I set the quantity to "5"
And I add the product to cart
And I view the cart
Then the quantity should be "5"
And the total should be "Rs. 7500"

---

## Scenario: Verify modal close behavior
Given I have added a product to cart
And the confirmation modal is displayed
When I click outside the modal area (if applicable)
Or press the ESC key
Then the modal should close
And I should remain on the current page

---

## Scenario: Rapid multiple additions to cart
Given I am on the products page
When I quickly add multiple products to cart in succession:
  - Add "Blue Top"
  - Click "Continue Shopping"
  - Add "Men Tshirt"
  - Click "Continue Shopping"
  - Add "Sleeveless Dress"
  - Click "View Cart"
Then all three products should appear in the cart
And no products should be missing or duplicated incorrectly

---

## Scenario: Cart functionality without user authentication
Given I am not logged in to the website
When I add products to the cart
And I navigate to the cart page
Then the cart functionality should work normally
And I should be able to view and modify my cart
And authentication should only be required at checkout

---

## End of Shopping Cart Test Cases
