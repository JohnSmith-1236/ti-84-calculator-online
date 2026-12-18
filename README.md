# TI-84 Formula Practice for Algebra and Graphing

TI-84 Formula Practice is a small command-line project for students who want short, focused maths warm-ups before using a graphing calculator. Each prompt is designed to make learners predict an answer first, then check the result with a graph, table, or calculator command. The practice topics cover slope, quadratic functions, and introductory statistics, which are common foundations for algebra, precalculus, and classroom calculator work.

For browser-based checking during homework or revision, students can use a [free TI 84 Calculator Online for students](https://ti84calculatonline.com/) to graph functions, inspect values, and compare a calculated result with the answer they worked out by hand.

## Why Practise This Way?

A graphing calculator is most useful when it supports reasoning instead of replacing it. A short practice prompt helps a student decide what should happen before pressing GRAPH. For example, the slope between two points should match the steepness and direction of the line. A quadratic graph should cross the x-axis at its real zeros. A statistics list should produce a mean and median that make sense for the size and spread of the data.

This project keeps those checks simple. Run one topic, solve the prompt on paper, and then verify the result with a calculator graph, table, or statistics menu. If the hand calculation and calculator result disagree, look for a sign error, a bracket error, an incorrect window, or a value entered into the wrong list.

## Practice Topics

### Slope and Linear Functions

The slope prompt asks learners to calculate the rate of change between two coordinate points. Students should identify the rise and run, simplify the fraction, and explain whether the line rises or falls as x increases. After calculating, graph the line and use a table to confirm that equal changes in x produce equal changes in y.

Key ideas include gradient, intercept, proportional change, and the connection between an equation in slope-intercept form and the shape of its graph.

### Quadratic Functions and Zeros

The quadratic prompt focuses on graphing a parabola and estimating where it crosses the x-axis. Students should look for the vertex, axis of symmetry, y-intercept, and real roots before using a calculator zero command. A table of values can confirm the sign change around each root, while the graph shows whether the parabola opens upward or downward.

Key ideas include factorisation, roots, turning points, symmetry, and the difference between an estimated graph reading and a calculated zero.

### Statistics Lists, Mean and Median

The statistics prompt uses a short data list so students can calculate the mean and median without hiding the method behind a long data set. Learners should order the values, find the middle value, add the values for the mean, and then compare both measures of centre. Entering the same list into a calculator statistics menu provides a useful check.

Key ideas include data lists, averages, median position, spread, and why one unusually large or small value can affect the mean more than the median.

## Installation

Install the command-line tool with Go:

```bash
go install github.com/JohnSmith-1236/ti-84-calculator-online@latest
```

## Usage

Run a slope practice prompt:

```bash
ti84-formula-practice --topic slope
```

Run a quadratic practice prompt:

```bash
ti84-formula-practice --topic quadratic
```

Run a statistics practice prompt:

```bash
ti84-formula-practice --topic stats
```

## Suggested Study Routine

1. Choose one topic and read the prompt carefully.
2. Write a predicted answer and the method used to reach it.
3. Check the result with a graph, table, or statistics list.
4. Record any mistake, such as a negative sign, bracket, angle mode, or graph window problem.
5. Repeat with a new prompt and explain the result in words.

Teachers and tutors can use the prompts as lesson starters, homework checks, or quick revision questions. Students can use them before a test to connect algebra methods with calculator features such as Y=, GRAPH, TABLE, TRACE, CALC, and STAT.

## Calculator Skills Covered

- Entering linear and quadratic functions
- Choosing a suitable graph window
- Reading intercepts and turning points
- Checking values in a table
- Estimating and calculating zeros
- Entering data into statistics lists
- Comparing mean, median, and spread
- Explaining a calculator result instead of copying it without understanding

## License

MIT
