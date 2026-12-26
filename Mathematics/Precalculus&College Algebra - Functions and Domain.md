Precalculus/College Algebra: Functions and Domain

**I. Study Guide**

This study guide reviews key concepts related to functions and finding their domain, drawing from the provided video excerpts.

**A. What is a Function?**

- A function is a relationship that maps one input to exactly one output.
- In the context of this course, inputs are typically represented by the variable $x$ (the independent variable), and outputs are typically represented by $y$ or $f(x)$ (the dependent variable).
- A key characteristic of a function is that a single input value will never produce more than one output value.
- Graphically, this means that a vertical line will only intersect the graph of a function at most once (Vertical Line Test, although not explicitly named in the sources, is the underlying principle).
- If an input gives more than one output, the relationship is not a function.

**B. Notation and Terminology**

- Function notation like $f(x)$, $g(x)$, or $h(x)$ is preferred over just $y$ because it helps distinguish between different functions and clearly indicates the independent variable.
- The independent variable (usually $x$) is the value you choose to plug into the function.
- The dependent variable (usually $y$ or the function notation, e.g., $f(x)$) is the output value that depends on the chosen input.
- An ordered pair $(x, y)$ or $(x, f(x))$ represents an input and its corresponding output, which can be plotted as a point on a graph.
- The **domain** is the set of all possible input values for which a function produces a real number output that is defined.
- The **range** is the set of all possible output values that a function can produce.

**C. Evaluating Functions**

- Evaluating a function means replacing the independent variable with a given value or expression.
- This can be done by taking the function's expression and substituting the independent variable with a "blank space" (represented by parentheses), and then plugging in the desired value or expression into those blank spaces.
- Parentheses are crucial when substituting expressions to maintain correct operations (multiplication, exponents, signs).
- After substituting, simplify the expression according to the order of operations.
- Evaluating a function for an expression (like $x+h$ or $-x$) can reveal properties of the function (e.g., testing for even or odd functions).

**D. Finding the Domain**

- For functions defined over real numbers, there are specific areas where issues with the domain arise, leading to outputs that are not real numbers or are undefined.
- These problematic areas for finding the domain include:
- **Even Roots (like Square Roots):** The expression inside an even root (the radicand) cannot be negative, as this results in an imaginary number. To find the domain restriction, set the radicand greater than or equal to zero ($\ge 0$) and solve for the independent variable.
- **Denominators of Fractions:** The denominator of a fraction cannot be equal to zero, as this results in an undefined value. To find the domain restriction, set the denominator equal to zero ($= 0$), solve for the independent variable, and these solutions are the values to _exclude_ from the domain.
- **Logarithms (discussed later in the course):** The argument of a logarithm must be strictly positive ($> 0$).
- If a function has multiple problem areas (e.g., a square root in the denominator), you must consider all restrictions simultaneously.
- If a function has no even roots with variables in the radicand, no denominators with variables, and no logarithms, its domain is typically all real numbers.
- The domain can be expressed using set-builder notation (e.g., ${x \mid x \ge a \text{ and } x \ne b}$) or interval notation (e.g., $[a, \infty)$ or $(-\infty, b) \cup (b, c) \cup (c, \infty)$). Parentheses exclude values, while brackets include values. Infinities always use parentheses.

**E. Distinction Between Square Root and Denominator Domain Issues**

- Square roots _tell you what they want_ (positive or zero inside), so you set the inside $\ge 0$. This gives you the interval of numbers that _are_ in the domain.
- Denominators _tell you what they can't have_ (zero on the bottom), so you set the denominator $= 0$. The solutions are the numbers that must be _excluded_ from the domain.
- Do not confuse setting the inside of a square root equal to zero with setting a denominator equal to zero.

**F. The Difference Quotient**

- The difference quotient, $\frac{f(x+h) - f(x)}{h}$, is a significant concept in calculus.
- It represents the slope of the secant line between two points on the graph of a function: $(x, f(x))$ and $(x+h, f(x+h))$.
- Evaluating the difference quotient involves three steps:

1. Find and simplify $f(x+h)$.
2. Subtract $f(x)$ from the simplified $f(x+h)$, being careful with parentheses and distributing the negative sign.
3. Divide the result by $h$ and simplify by factoring out $h$ from the numerator and canceling with the denominator.

- The primary goal when simplifying the difference quotient is to cancel the $h$ in the denominator. This typically requires all terms in the numerator without an $h$ to cancel out after subtraction.

**II. Quiz**

Answer the following questions in 2-3 sentences each, drawing from the provided source material.

1. What is the fundamental definition of a function, according to the provided excerpts?
2. Explain the difference between an independent variable and a dependent variable.
3. Why is function notation ($f(x)$, $g(x)$, etc.) preferred over simply using $y$?
4. Describe the "blank space" method for evaluating functions.
5. Identify the two main problem areas discussed in the excerpts that can restrict a function's domain over real numbers.
6. When finding the domain for a function with a square root, what inequality do you set up and why?
7. When finding the domain for a function with a denominator containing a variable, what equation do you set up and why?
8. How do you express the domain of a function using interval notation when specific values must be excluded?
9. What does the difference quotient represent graphically?
10. What is the primary goal when simplifying the difference quotient algebraically?

**III. Essay Format Questions**

Suggest five essay format questions based on the source material. Do not provide answers.

1. Discuss the importance of understanding the definition of a function in the context of precalculus and calculus, explaining how the "one input, one output" rule simplifies graphical analysis and other mathematical operations.
2. Compare and contrast the methods for finding the domain of functions involving square roots and denominators. Explain the underlying reasons for the different algebraic approaches used for each.
3. Analyze the process of evaluating a function for an expression (such as $x+h$ or $-x$). Explain the significance of this process beyond simple numerical evaluation and discuss its potential applications in function analysis.
4. Explain the concept of the difference quotient, including its components, the process for evaluating it, and its graphical interpretation as a slope. Discuss why this concept is considered fundamental for understanding calculus.
5. Using examples from the excerpts, explain how algebraic notation and the structure of an equation can indicate whether a relationship is a function or not, particularly focusing on the role of solving for the dependent variable and identifying potential issues like plus/minus signs.

**IV. Glossary of Key Terms**

- **Function:** A relationship that maps each input value to exactly one output value.
- **Domain:** The set of all possible input values for a function that produce a real number output that is defined.
- **Range:** The set of all possible output values that a function can produce.
- **Input:** The value that is plugged into a function (typically the independent variable).
- **Output:** The value produced by a function for a given input (typically the dependent variable).
- **Independent Variable:** The variable representing the input values of a function, which are typically chosen freely (e.g., $x$).
- **Dependent Variable:** The variable representing the output values of a function, which depend on the input values (e.g., $y$ or $f(x)$).
- **Evaluating a Function:** The process of substituting the independent variable in a function's expression with a given value or expression and simplifying.
- **Radicand:** The expression or number inside a radical symbol (like a square root).
- **Undefined:** A value that cannot be determined, often resulting from operations like division by zero.
- **Imaginary Number:** A number that is not a real number, often resulting from taking the square root of a negative number.
- **Set-Builder Notation:** A mathematical notation used to describe the elements of a set based on a condition (e.g., ${x \mid x > 5}$).
- **Interval Notation:** A mathematical notation used to represent intervals of numbers on a number line using parentheses and brackets (e.g., $[2, \infty)$).
- **Difference Quotient:** The expression $\frac{f(x+h) - f(x)}{h}$, which represents the slope of the secant line between two points on a function's graph.
- **Vertical Asymptote:** A vertical line that a function's graph approaches but never touches, often occurring where the denominator of a rational function is zero for values that do not also make the numerator zero.
- **Hole (Removable Discontinuity):** A single point missing from a function's graph, often occurring where a factor in the denominator of a rational function cancels with a factor in the numerator.

**V. Quiz Answer Key**

1. According to the excerpts, a function is a relationship that takes one input and maps it mathematically to one output. You plug in one number, and you get one number out.
2. The independent variable is the input value you choose to plug into the function (usually $x$). The dependent variable is the output value that is determined by the independent variable (usually $y$ or $f(x)$).
3. Function notation is preferred because it helps distinguish between different functions (giving them unique names like $f$, $g$, or $h$) and clearly indicates the independent variable the function is based on.
4. The "blank space" method involves replacing the independent variable in a function's expression with parentheses. The value or expression to be evaluated is then placed inside these parentheses before simplifying.
5. The two main problem areas for finding a function's domain over real numbers are when variables appear under an even root (like a square root) or in the denominator of a fraction.
6. When finding the domain for a square root function, you set the expression inside the square root (the radicand) greater than or equal to zero ($\ge 0$). This is because the radicand must be non-negative to produce a real number output.
7. When finding the domain for a function with a variable in the denominator, you set the denominator equal to zero ($= 0$). The solutions to this equation represent the values that make the function undefined and must be excluded from the domain.
8. To express the domain with excluded values using interval notation, you use parentheses around the excluded value(s) and the union symbol ($\cup$) to combine the intervals that are in the domain. The intervals are typically written in order from left to right on the number line.
9. Graphically, the difference quotient $\frac{f(x+h) - f(x)}{h}$ represents the slope of the secant line connecting the points $(x, f(x))$ and $(x+h, f(x+h))$ on the function's graph.
10. The primary goal when simplifying the difference quotient is to factor out the $h$ from the numerator so that it can be canceled with the $h$ in the denominator.