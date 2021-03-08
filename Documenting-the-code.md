# Documenting the code

Student projects have a specific nature of short cadences and high personnel rotation, hence it is vital to remember about documenting your code properly, so that when another pack of students look at your code in the future, they can instantly understand what its general purpose is. To ensure that, we recommend documenting your code in following ways.

## Docstrings

Each module, class and method should contain a docstring describing its purpose. Make sure not to simply repeat method's name, but explain its use in greater detail e.g. method `create_generator` should not have a description `Create generator` but rather `Return a generator yielding numbers from a to b`. Make sure to include parameters descriptions as well - they are the very first help you will look for when using a new method that you are not the author of (if you use PyCharm - ctrl+q). We will use [reStructuredText](https://gist.github.com/jesuGMZ/d83b5e9de7ccc16f71c02adf7d2f3f44) docstring format as it is the most commonly used in Python. Please refer to [PEP-257](https://www.python.org/dev/peps/pep-0257/) for more detailed info.

## Variable names

Proper variable naming can save a lot of time understanding what the purpose of your code is. Instead of naming variables as `i`, `x` or `t1`, give them longer descriptive names e.g. `current_sample_gradient` or `EPOCHS_NUMBER`. Please refer to [PEP-8](https://www.python.org/dev/peps/pep-0008/) for more detailed info.

## README

Include all important user features of your code in README file. It is the first place that the user will be looking for when trying to use our code, so make sure that it is easily understandable for people not familiar with the project. Remember to use proper Markdown syntax!

## Comments

Inline comments can be helpful to understand the reason for a particular complicated line of code. Please make sure to keep them succinct and a general rule of thumb is - try to write code understandable enough so that you don't need to write comments.