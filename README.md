# shopping-bill-calculator
Python Mini Project-Shopping Bill Calculator
# Shopping Bill Calculator

**Python Mini Project – Class 5**

# 1. Project Description

The Shopping Bill Calculator is a beginner-level Python mini project that calculates the total shopping amount based on product price and quantity.

The program applies discounts according to the purchase amount, calculates 5% tax on the discounted amount, and generates a final shopping bill.

## 2. Objectives

- To understand Python conditional statements.
- To practice variables and data types.
- To perform arithmetic calculations.
- To apply discounts based on purchase amount.
- To calculate tax and final payable amount.
- To validate user inputs.

## 3. Technologies Used

- Programming Language: Python
- Concepts: Variables, Data Types, Input/Output, Operators, If, Elif and Else Statements.

## 4. Features

- Accepts customer and product details.
- Calculates subtotal using price and quantity.
- Applies discounts based on purchase amount.
- Calculates 5% tax after discount.
- Validates product price and quantity.
- Generates a structured shopping bill.

## 5. Discount Criteria

| Purchase Amount | Discount |
|---|---:|
| ₹10,000 or above | 25% |
| ₹5,000 – ₹9,999.99 | 20% |
| ₹3,000 – ₹4,999.99 | 15% |
| ₹1,000 – ₹2,999.99 | 10% |
| Below ₹1,000 | 0% |

## 6. Tax Calculation

A fixed tax of 5% is applied to the amount remaining after the discount.

**Formulas:**

- Subtotal = Price × Quantity
- Discount Amount = Subtotal × Discount Percentage / 100
- Taxable Amount = Subtotal − Discount Amount
- Tax Amount = Taxable Amount × 5 / 100
- Final Amount = Taxable Amount + Tax Amount

## 7. How to Run the Project

1. Install Python on your computer.
2. Download or clone this repository.
3. Open the project folder.
4. Run the following command:

```bash
python shopping_bill.py
```

5. Enter the customer name, product name, price and quantity.
6. The program displays the calculated shopping bill.

## 8. Sample Input

```text
Enter customer name: Alex
Enter product name: Keyboard
Enter the product price: 1500
Enter the product quantity: 4
```

## 9. Sample Output

```text
SHOPPING BILL

Customer: Alex
Product: Keyboard
Unit Price: 1500.0
Quantity: 4

Subtotal: 6000.0
Discount Percentage: 20 %
Discount Amount: 1200.0
Taxable Amount: 4800.0
Tax Percentage: 5 %
Tax Amount: 240.0

Final Amount: 5040.0

Thank you for shopping!
```

## 10. Concepts Learned

Through this project, I practiced:

- Python variables and data types.
- User input and output.
- Type conversion.
- Arithmetic operators.
- Comparison operators.
- Logical operators.
- Conditional statements (if, elif and else).
- Basic input validation.

## 11. Project Structure

```text
shopping-bill-calculator/
│
├── README.md
└── shopping_bill.py
```

## 12. Conclusion

This mini project helped me understand the practical application of Python programming concepts. It improved my knowledge of conditional statements, arithmetic operations and basic problem-solving.

---

**Project Type:** Python Beginner Mini Project  
