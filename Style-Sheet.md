# Naming Conventions

+ Function names must to be verbs.
+ Variable and constant names must to be nouns.
+ Constant and variable names must follow the pattern underscore_case.
+ Variable names must be written on lower case.
```c
int lives_left = 0;
```

+ Constant names must be in capital letters.
```c
int const NUMBER_OF_LIVES = 3;
```

+ Variable, function and class names must be clear, unambiguous, and descriptive. Avoid abbreviations.
+ All variables and constants must be declared one at a time so that a comment on the meaning of the variable can be provided.
```c
int lives_left = 0; /* player's remaining lives */
double total_distance = 0; /* player’s total distance traveled */
```

+ All functions that return a bool should ask a true/false question, such as "is_visible()", or "should_clear_buffer()".
+ Functions that return a value must describe the return value; the name must make clear what value the function will return. This is particularly important for boolean functions.
```c
bool check_value(int value) {...} /* what does true mean? */
bool is_value_not_null(FTea Tea) {...} /* name makes it clear true means value is not null */
```

+ Only control variables can be named with just one letter. In these cases the letters “i” and “j” are recommended.
```c
for (int i = 0; i <= lives_left; i++){
  /* nothing to do */
}
```

+ In vector and string names, must not have space between the variable name and the brackets; between the brackets and the inside numbers; and between the brackets.
```c
int matrix[5][5] = 0;
```

+ Do not use hungarian notation.
```c
char any_msg;
int i_nbr;
```

# Comments

+ Make sure to update comments when you change the intent of a piece of code.
+ The style for comments is the C89 "/* ... */" style. Don't use C99-style "// ..." comments.
+ The preferred style for long (multi-line) comments is:
```c
/*
 * This is the preferred style for multi-line
 * comments in the source code.
 * Please use it consistently.
 *
 * Description:  A column of asterisks on the left side,
 * with beginning and ending almost-blank lines.
 */
```



## Guidelines

+ Write self-documenting code.
```c
/* Bad: */
t = s + l + b;

/* Good: */
total_leaves = small_leaves + large_leaves - small_and_large_leaves;
```

+ Write useful comments.
```c
/*
 * Bad:
 * increment leaves
 */
leaves = leaves + 1;

/*
 * Good:
 * we know there is another tea leaf
 */
leaves = leaves + 1;
```

+ Do not comment bad code - rewrite it.
```c
/*
 * Bad:
 * total number of leaves is sum of
 * small and large leaves less the
 * number of leaves that are both
 */
t = s + l + b;

/* Good: */
total_leaves = small_leaves + large_leaves - small_and_large_leaves;
```

+ Do not contradict the code.
```c
/*
 * Bad:
 * never increment leaves!
 */
leaves = leaves + 1;

/*
 * Good:
 * we know there is another tea leaf
 */
leaves = leaves + 1;
```

# General Style Issues

+ Do not use magic numbers. Declare a constant to be used instead of a number.`
```c
const int unsigned MONTHS_QUANTITY = 12;
for (i = 0; i < MONTHS_QUANTITY ; i++){
  anual_salary = anual_salary + salary;
}
```

+ All variables must be initialized when declared, making clear their intention, even  when the valor is changed after. The initial valor should be zero or null.
```c
int lives_left = 0;
char player_name[SIZE_TEXT_FIELD] = {};
```

+ Declare the variables near to the use, trying to reduce the distance between the declaration and the use.
```c
for (int i = 0; i <= [10]; i++){
  int number = 0; /* value setted only for initialization */

  printf(“Type a number: ”);
  scanf(“%d”, &number);
}
```

+ Prefer to use constants and variables locals instead of global ones.
+ When declaring a variable or constant, always write a comment which specifies the unity of measure used.
```c
const double WALL_HEIGHT = 3.14; /* width in meters */
```
+ When a method receives one variable that will not be changed, this must be declared as constant.
```c
double const PAYMENT;
```

+ Always when the variable will not assume negative values, it must be declared
as unsigned.
```c
int unsigned age = 1;
```