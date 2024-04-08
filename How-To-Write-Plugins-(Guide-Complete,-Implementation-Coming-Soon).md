# Writing Plugins for Miles

This guide provides detailed instructions on writing and documenting plugins for the voice assistant, Miles, focusing on the structure and formatting required for `plugin.py`.

## Understanding Docstrings in Python

A **docstring** is a string literal specified in source code that is used, like a comment, to document a specific segment of code. Unlike conventional comments, docstrings are retained throughout the runtime of the program. This allows the programmer to inspect these comments at run time, for instance, to generate documentation.

### Where Docstrings Go

In Python, a docstring is placed in the immediate line after the definition of a function, class, module, or method. It begins and ends with triple quotes (`"""`), allowing for multiline comments.

#### Example of a Function with a Docstring

```python
def example_function(param1, param2):
    """
    This is a docstring for documentation of the example_function.
    
    Parameters:
    param1 (int): Description of param1.
    param2 (str): Description of param2.
    """
    pass
```
*Please note that this is not correct formatting for Miles, this is just an explanation*
## Defining Parameters in Functions

Parameters are the names used in a function definition to specify the kinds of arguments that the function can accept. In the context of plugins for Miles, parameters define the data you can pass to the function to influence its behavior or output.

### Using Parameters

When calling a function, you can provide values (arguments) for its parameters. This allows the same function to operate on different data, providing different results based on the inputs.

#### Example with Parameters

```python
def greet(name, message="Hello"):
    """
    Greets a person with a message.
    
    Parameters:
    name (str): The name of the person.
    message (str): (Optional) A custom message. Defaults to "Hello".
    """
    print(f"{message}, {name}!")
```
*Please note that this is not correct formatting for Miles, this is just an explanation*

This function can be used inside or outside of the voice assistant. When used outside, you directly provide arguments for its parameters:

```python
greet("Alice", "Welcome")  # Outputs: Welcome, Alice!
```

When integrated with Miles, the voice assistant might dynamically choose the parameters for you based on the context or specific commands given by the user.

## Writing Plugin Functions for Miles

Ensure your plugin functions adhere to these guidelines for seamless integration:

- All functions must reside in a file named `plugin.py`.
- Each function must have a well-defined task and return JSON formatted results.
- Properly document each function with a docstring detailing its purpose, parameters, and return type.

### Docstring Format for Plugins

Each function's docstring must follow a specific format for Miles to parse and understand its capabilities:

- **Description**: Clearly state the function's purpose at the beginning.
- **Parameter Descriptions**: For each parameter, describe its purpose and whether it is optional.
- **Required Parameters**: Explicitly list all required parameters.

#### Example

```python
def fetch_weather(city: str, metric: bool = True):
    """
    Description: Fetches and returns the current weather for a specified city.
    
    Parameter Description for {city}: The name of the city for which to fetch the weather.
    
    Parameter Description for {metric}: (Optional) Whether to use metric units. Defaults to True.
    
    Required Parameters: {city}
    """
    # Typically the logic for the weather API would then go here, just like in a normal function.
    return {"data": "Weather data here"}
```
After that code is sent through the tool generator, it pops out JSON like this:
```JSON
[
    {
        "type": "function",
        "function": {
            "name": "fetch_weather",
            "description": "Fetches and returns the current weather for a specified city.",
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {
                        "type": "string",
                        "description": "The name of the city for which to fetch the weather."
                    },
                    "metric": {
                        "type": "boolean",
                        "description": "(Optional) Whether to use metric units. Defaults to True."
                    }
                },
                "required": [
                    "city"
                ]
            }
        }
    }
]
```

## What if I don't type it right?
If you don't enter the docstring formatting correctly, like in this case where I purposely didn't include a double new line after the parameter description, then you might see this happen:

#### Incorrectly written example Plugin:
```python
def calculate_discount(price: float, discount_rate: float, is_member: bool = False):
    """
    Description: Calculates the final price after applying a discount rate. Members receive an additional 5% discount.
    
    Parameter Description for {price}: The original price of the item.
    Parameter Description for {discount_rate}: The discount rate to apply to the original price. Represented as a decimal (e.g., 0.2 for 20% off).
    
    Parameter Description for {is_member}: (Optional) Indicates if the customer is a member. Members receive an additional 5% discount. Defaults to False.
    
    Required Parameters: {price, discount_rate}
    """
    member_discount = 0.05 if is_member else 0
    final_discount = discount_rate + member_discount
    final_price = price * (1 - final_discount)
    return {"final_price": final_price}
```

After running it through the tool generator, you get this:

#### Incorrectly generated JSON:

Notice that the descriptions for the parameters `{price}` and `{discount_rate}` aren't filled out correctly, this is because the tool generator can't parse the docstring if it doesn't have double spaced new lines between each entry.

```JSON
[
    {
        "type": "function",
        "function": {
            "name": "calculate_discount",
            "description": "Calculates the final price after applying a discount rate. Members receive an additional 5% discount.",
            "parameters": {
                "type": "object",
                "properties": {
                    "price": {
                        "type": "number",
                        "description": ""
                    },
                    "discount_rate": {
                        "type": "number",
                        "description": ""
                    },
                    "is_member": {
                        "type": "boolean",
                        "description": "(Optional) Indicates if the customer is a member. Members receive an additional 5% discount. Defaults to False."
                    }
                },
                "required": [
                    "price",
                    "discount_rate"
                ]
            }
        }
    }
]
```

