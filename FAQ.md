# Parsing

## How can I influence the parse tree (intermediary tree)?

You have very limited options for influencing the output of `parser#parse`. The only thing you can do is add your `.as(...)` marks in strategic places. This is intentional, parslet is opinionated that way. 

The recommended way of making the output of your parser look like you want it is by using the transformers to transform the hash into an abstract syntax tree (or anything else you'd like). The parse tree (intermediary tree) is not supposed to be the output of your parser. 

And since the parse tree (intermediary tree) is a plain old Ruby hash, you could also use any bit of Ruby code to traverse and modify that hash. 

# Features

## When are you going to implement left recursion?

Probably never. Here's where all attempts at doing so have failed up until now: 
 * Code complexity - left recursion introduces another indirection that makes the evolution of parslet hard. 
 * Speed - Execution speed matters and left recursion doesn't help. 
 * Understandability - Once we introduce left recursion, the top down metaphor of methods calling methods doesn't hold at all anymore. (See infinite recursion question) 

If you're parsing infix expressions of any kind, take a look at the infix expression parsing engine instead, it will get you there quicker. 
