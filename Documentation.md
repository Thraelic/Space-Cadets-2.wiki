This is attempt at a interpreter for the Bare Bones language.

The Syntax is defined below:

Note: All lines apart from comments must end in a ';'

"incr 'IDENTIFIER';" -- Increment the variable with the name <IDENTIFIER> by one

"decr 'IDENTIFIER';" -- Decrement the variable with the name <IDENTIFIER> by one

"clear 'IDENTIFIER';" -- Set the value of the variable with the name <IDENTIFIER> to 0


"while 'IDENTIFIER' not 'NUMBER' do;" -- Repeat the following statement(s) until the variable named 'IDENTIFIER' is equal to the number 'NUMBER'

"end;" -- defines the end of a while loop


"sub 'IDENTIFIER';" -- Defines the start of a subroutine this can be called using the name 'IDENTIFIER'

"end sub;" -- Defines the end of a subroutine.

Note: As with lua subroutines are only recognised once the line where they are defined is reached 


"if 'STATEMENT 1' 'OPERATOR' 'STATEMENT 2';" -- Compares the two statements with the operator in 'OPERATOR' this uses the default java operators:

"==" - equivilent

"!=" - not equivilent

">=" - greater than or equal to

"<=" - less than or equal to

"<"  - less than

">"  - greater than

Statements can be defined as follows:

'IDENTIFIER or NUMBER' 

'IDENTIFIER or NUMBER' 'OPERATOR' 'IDENTIFIER or NUMBER'

Valid operators are: '+', '-', '/', '*'

"else;" -- Defines a optional if statement for a if statement

"end if;" -- Defines the end of a if statement


"#'text'" -- This line will not be interpreted as it is a comment
