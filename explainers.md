---
layout: default
title: Assignments
---

## Explainers

*This page contains selected snippets and tips that can be helpful for solving the required parts of the course*

### Docstrings - examples

In short, the purpose of a docstring is to enable someone else to quickly understand and use your function without necessarily looking at the code.
There are several schemas for how a docstring should look, for example the [Google convention](https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html). 
How much information you include generally depends on how complicated your function is. Some cases may only require a single line description, while others can be much richer. Here are some minimal examples:

#### Level 1: Very simple helper function
```python
def frequency(period: float) -> float:
    """Calculate the frequency from an oscillation period"""
    return 1.0 / period
```
The calculation is extremely simple and we dont want to overcomplicate documentation. However, here we leave it open if the frequency is in Hz or Rad/s. 
We could add unit information to the naming conventions, but that gets clutters. Instead we can expand on the docstring!

#### Level 2: Docstring caries essential information that is otherwise implicit or hidden in comments
```python
def speed(distance: float, time: float) -> float:
    """
    Calculate the average speed of an object.

    Args:
        distance: the distance travelled in meters [m]
        time: the ellapsed time in miliseconds [ms]

    Returns:
        Average speed in meters per second [m/s]
    """
    time_seconds = time / 1000
    return distance / time_seconds
```
Here the function itself remains simple, but we document an otherwise hidden choice of units and made it clear how to interpret inputs and outputs.
**Importantly, this information is now available in VS Code when you start to write `speed(dis...` or if you hover your mouse over the function name!**
This enables you and others to import and use your functions without necessarily having to look up the underlying code.

#### Level 3: Specify behavior on errors and provide a helpful example
```python
def speed(distance: float, time: float) -> float:
    """
    Calculate the average speed of an object.

    Args:
        distance: the distance travelled in meters [m]
        time: the ellapsed time in miliseconds [ms]

    Returns:
        Average speed in meters per second [m/s]

    Raises:
        ValueError: if distance is negative or time is non-positive
    
    Example:
        >>> speed(100, 20)
        5000.0
    """
    if distance < 0 or time <= 0:
        raise ValueError(f"Invalid distance or time. Expected positive but got distance={distance} time={time}")

    time_seconds = time / 1000
    return distance / time_seconds
```
