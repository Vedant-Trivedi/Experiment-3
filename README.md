# Experiment-3
## LAB REPORT: STUDY OF PYTHON TUPLES
Student Name: Vedant Trivedi

PRN: 25070123121

Experiment No: 3

Date: February 3, 2026

--------------------------------------------------------------------------------
1. AIM:
--------------------------------------------------------------------------------
To explore the properties of Python tuples, including their immutability, indexing, slicing, concatenation, and the use of built-in functions for data analysis and unpacking.

--------------------------------------------------------------------------------
2. THEORY:
--------------------------------------------------------------------------------
A Tuple is a collection which is ordered and immutable (unchangeable). While lists use square brackets, tuples are defined with parentheses (). Key concepts include:

Immutability: Once a tuple is created, you cannot change its values, add, or remove elements. Attempting to do so results in a TypeError.

Memory Efficiency: Tuples are generally faster and consume less memory than lists because of their static nature.

Concatenation & Repetition: Using the + operator to join tuples creates a new tuple in memory (address changes), whereas list concatenation often modifies the list in place (address remains same).

Unpacking: The ability to extract tuple values directly into variables.

Built-in Functions: Using count(), len(), max(), and sum() to analyze fixed datasets.

--------------------------------------------------------------------------------
3. LOGIC:
--------------------------------------------------------------------------------
The implementation focuses on the fundamental differences between mutable and immutable structures:

Integrity Verification: Demonstrating that tuples do not support item assignment, ensuring data remains constant throughout the program execution.

Memory Address Tracking: Comparing the id() of tuples and lists during concatenation to observe how Python handles memory allocation for immutable vs. mutable types.

Data Processing: Utilizing tuples to store fixed records (like exam results or weekly attendance) where the structure of the data should not be accidentally altered.

--------------------------------------------------------------------------------
4. ALGORITHM (Attendance Record Management):
--------------------------------------------------------------------------------
Start.

Input: Accept a string input representing a week's attendance (e.g., "PPAPAPA").

Conversion: Convert the input string into a tuple of characters to ensure the record remains immutable.

Analysis:

Use the .count('P') method to find total present days.

Use the .count('A') method to find total absent days.

Validation: Check if the count of 'A' is greater than zero.

Output: Display the summary and a specific notification if any absences occurred.

End.

--------------------------------------------------------------------------------
5. CONCLUSION:
--------------------------------------------------------------------------------
Through this experiment, I learned that while tuples share similarities with lists regarding indexing and slicing, their immutability is a critical feature for data security and integrity. By monitoring the id() of objects, I observed that modifying a tuple actually creates a new object, whereas lists can be modified in place. Tuples are ideal for "read-only" data like exam records or attendance logs where accidental modification must be prevented.

================================================================================
