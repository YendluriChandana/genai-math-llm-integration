## Integration of a Mathematical Calulations with a Chat Completion System using LLM Function-Calling

### AIM:
To design and implement a Python function for calculating the volume of a cylinder, integrate it with a chat completion system utilizing the function-calling feature of a large language model (LLM).

### PROBLEM STATEMENT:

Design and implement a system where a user can input dimensions of a cylinder (radius and height),
and the system calculates its volume by invoking a Python function using the function-calling capabilities of an LLM.


### DESIGN STEPS:

1. Import necessary libraries, including OpenAI for LLM integration and math for mathematical operations.
2. Define a Python function to calculate the volume of a cylinder based on its radius and height.
3. Integrate the function into an LLM-based chat completion system with function-calling capabilities.



### PROGRAM:
```

import math

# Function to calculate the volume of a cylinder
def calculate_cylinder_volume(radius, height):
    return math.pi * radius ** 2 * height


# Function to simulate LLM function calling
def mock_llm_function_call(function_name, arguments):

    if function_name == "calculate_cylinder_volume":
        volume = calculate_cylinder_volume(**arguments)
        return {"volume": volume}

    else:
        return {"error": "Function not recognized"}


# Main function
def main():

    user_message = "What is the volume of a cylinder with radius 4 and height 8?"

    print("User:", user_message)

    # LLM identifies the function and arguments
    function_name = "calculate_cylinder_volume"
    arguments = {
        "radius": 4,
        "height": 8
    }

    # Call the function
    response = mock_llm_function_call(function_name, arguments)

    print("LLM Function Output:", response)

    # Display the result
    if "volume" in response:
        print(f"Bot: The volume of the cylinder is {response['volume']:.2f}.")
    else:
        print("Bot: Sorry, there was an error processing your request.")


# Execute the program
if __name__ == "__main__":
    main()
```



### OUTPUT:

```
User: What is the volume of a cylinder with radius 4 and height 8?
LLM Function Output: {'volume': 402.1238596594935}
Bot: The volume of the cylinder is 402.12.
```


### RESULT:
Hence the programme is successfully executed

