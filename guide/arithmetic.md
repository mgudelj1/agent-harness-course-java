# Arithmetic helper for lesson 02

The tool protocol is the exercise in lesson 02. Use this arithmetic helper as supplied, or implement the same public method yourself. Its grammar supports decimal numbers, unary signs, parentheses, and the four ordinary arithmetic operators. Division uses DECIMAL128 rounding. A malformed expression, division by zero, or an expression exceeding 200 characters raises an exception that the tool dispatcher can report.

### `src/main/java/dev/harness/core/Calculator.java`

```java
package dev.harness.core;

import java.math.BigDecimal;
import java.math.MathContext;

/** Recursive descent: sum -> product -> unary -> atom. */
public final class Calculator {
    private final String input;
    private int index;

    private Calculator(String input) { this.input = input; }

    public static String evaluate(String input) {
        if (input.length() > 200) throw new IllegalArgumentException("Expression exceeds 200 characters");
        var parser = new Calculator(input);
        BigDecimal value = parser.sum();
        parser.skipSpaces();
        if (parser.index != input.length()) throw parser.error();
        return value.stripTrailingZeros().toPlainString();
    }

    private BigDecimal sum() {
        var value = product();
        while (true) {
            if (take('+')) value = value.add(product());
            else if (take('-')) value = value.subtract(product());
            else return value;
        }
    }

    private BigDecimal product() {
        var value = unary();
        while (true) {
            if (take('*')) value = value.multiply(unary());
            else if (take('/')) value = value.divide(unary(), MathContext.DECIMAL128);
            else return value;
        }
    }

    private BigDecimal unary() {
        if (take('-')) return unary().negate();
        if (take('+')) return unary();
        if (take('(')) {
            var value = sum();
            if (!take(')')) throw error();
            return value;
        }
        skipSpaces();
        int start = index;
        while (index < input.length() && (Character.isDigit(input.charAt(index)) || input.charAt(index) == '.')) index++;
        if (start == index) throw error();
        return new BigDecimal(input.substring(start, index));
    }

    private boolean take(char c) {
        skipSpaces();
        if (index >= input.length() || input.charAt(index) != c) return false;
        index++;
        return true;
    }

    private void skipSpaces() {
        while (index < input.length() && Character.isWhitespace(input.charAt(index))) index++;
    }

    private IllegalArgumentException error() {
        return new IllegalArgumentException("Invalid expression at character " + index);
    }
}
```

[Return to lesson 02](../lessons/02-first-tool.md)
