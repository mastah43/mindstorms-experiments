# Project: Lego Mindstorms Experiments

## Project Description

Python based application to steer Lego Mindstorms Inventor Kit 51515 based robots via bluetooth connection.

## TechStack

- Programming Language: Python
- Unit tests: PyTest

## Code Style

- PEP 8, 4 spaces
- Type annotations required
- snake_case functions, PascalCase classes

## On Software Quality

Functions should be small (ideally 1-4 lines), do one thing, and have low indentation levels to enhance readability.

Limit the number of function arguments to no more than three for simplicity and clarity.

Avoid passing boolean flags into functions as they often indicate different behaviors better handled by separate functions.

Eliminate duplicated code by adhering to the DRY (Don't Repeat Yourself) principle—extract duplicated logic into reusable functions.

Write code that reads like well-written prose and avoid code that demands double takes or surprises the reader.

Choose meaningful, pronounceable variable names that indicate their purpose clearly.

Follow the Command Query Separation principle: functions either perform an action (command) or return data (query), but not both.

Write pure functions where possible that don’t have side effects or alter input arguments.

Prefer throwing exceptions over returning error codes to handle errors cleanly.

Keep code well-formatted with consistent rules, vertical spacing, small files, and variables declared close to their use.

Comments should not repeat what the code is saying. Instead, reserve comments
for explaining **why** something is being done, or to provide context that is not
obvious from the code itself.
