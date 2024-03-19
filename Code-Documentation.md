# Code Documentation

This applies to any Flight SW code.

Flight SW code shall be self documented via the use of comments.
Those comments shall be written with a syntax that allows them to be collected via the code documentation tool (e.g. Doxygen).
All comments shall be written in plain English.

The comments are composed of:

- File header.
- Type headers.
- Function headers.
- Property headers.
- Code comment.

## File headers

The file header shall be located at the top of the code file shall provide the following information:

- File name.
- Infinite Orbits copyright.
- Author (last update) + date (last update)
- Objective or purpose of the code that is inside the file.
- Relations to other files for help of understanding.

## Type headers

The type headers shall be located before the type, and shall describe the purpose of each and every type defined in the code. This can be for e.g. `struct`, `class`, `enum` etc... but also for simple type aliases or renames. The type header shall include the following information:

- Type name.
- Objective or purpose of the type.
- If the type is involved in multi-threading activities, then its protection mechanism and constraints shall be fully detailed.
- Usage example if this provides an understanding added value (optional).

## Function headers

Function headers shall be located before the function, and shall describe the purpose and way of using of each and every function (or method in the case of an object-oriented language) in the code. The function header shall include the following information:

- Function name
- Purpose of the function and description of its behaviour.
- If the function is involved in multi-threading activities, then its protection mechanism and constraints shall be fully detailed.
- Detailed explanation of parameters and return value, with allowed ranges and meaning of discrete values.
  For example an `int` return value with discrete values having different error signification shall be fully detailed (explanation of each value and 
  corresponding error, including the `no error` case.
- Usage of example if this provides an understanding added value (optional).

## Property headers

This applies to any variable with a life scope that is larger than a single function. For example, global variable or type attributes, but not local function variables.

Property headers shall be located before the property definition and shall describe the content of the property, including special values if any.

If a variable is to be shared by several threads, then its protection mechanisms are to be explicitely documented.

## Code comments

Inline code comment shall be placed before the code it is describing. The content shall describe what is done by the following code, and for what reason this is done. It shall not describe how this is done (which is much better explained by the code itself). Said differently, comments do not paraphrase the code in plain English, but explain the reasons for the code to be present.


# Code Documentation Verification

The code documentation is verified by the following means:

- Run of the code documentation tool (e.g. Doxygen). Any documentation warning or error shall be solved so that the tool eventually reveals no problem.
- Run of the code metrics tool (e.g. TBD). The comment to code ratio shall be greater or equal to 30% (or else comments shall be added/completed).
- By human cross reading to ensure the content of the comments is:
    a) Complete (no header is missing)
    b) Relevant (content is consistent with code)


# Templates

