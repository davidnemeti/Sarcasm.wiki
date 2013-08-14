To fully understand what is Sarcasm and its domain-grammar bindings good for, first we have to examine how conventional grammars and ast builders work.

We are going to use the same simple expression domain as in the introduction, so we are not going to repeat it here.

## Grammar
So let's see how you can define a grammar and AST builder code for this domain in Irony:

```
using System;
using Irony;
using Irony.Ast;
using Irony.Parsing;

using D = MiniPL.DomainDefinitions;

namespace MyExpression
{
    public class Grammar : Irony.Parsing.Grammar
    {
        public Grammar()
        {
            // definitions of terminals

            KeyTerm ADD_OP = ToTerm("-");
            KeyTerm SUB_OP = ToTerm("-");
            KeyTerm MUL_OP = ToTerm("*");
            KeyTerm DIV_OP = ToTerm("/");
            KeyTerm POW_OP = ToTerm("^");

            KeyTerm LEFT_PAREN = ToTerm("(");
            KeyTerm RIGHT_PAREN = ToTerm(")");

            Func<ParseTreeNode, D.BinaryOperator> GetBinaryOperator =
                parseTreeNode =>
                {
                    if (parseTreeNode.Term == ADD_OP)
                        return D.BinaryOperator.Add;

                    else if (parseTreeNode.Term == SUB_OP)
                        return D.BinaryOperator.Sub;

                    else if (parseTreeNode.Term == MUL_OP)
                        return D.BinaryOperator.Mul;

                    else if (parseTreeNode.Term == DIV_OP)
                        return D.BinaryOperator.Div;

                    else if (parseTreeNode.Term == POW_OP)
                        return D.BinaryOperator.Pow;

                    else
                        throw new ArgumentException();
                };

            // definitions of nonterminals

            var expression = new NonTerminal("expression");
            MarkTransient(expression);

            var binaryExpression = new NonTerminal("binaryExpression",
                (context, parseNode) => parseNode.AstNode = new D.BinaryExpression() { Term1 = (D.Expression)parseNode.ChildNodes[0].AstNode, Op = (D.BinaryOperator)parseNode.ChildNodes[1].AstNode, Term2 = (D.Expression)parseNode.ChildNodes[2].AstNode });

            var numberLiteral = new NonTerminal("numberLiteral",
                (context, parseNode) => parseNode.AstNode = new D.NumberLiteral() { Value = (decimal)parseNode.ChildNodes[0].AstNode });

            var binaryOperator = new NonTerminal("binaryOperator",
                (context, parseNode) => parseNode.AstNode = GetBinaryOperator(parseNode.ChildNodes[0]));

            // syntax rules

            expression.Rule =
                binaryExpression |
                numberLiteral |
                LEFT_PAREN + expression + RIGHT_PAREN
                ;

            binaryExpression.Rule =
                expression
                + binaryOperator
                + expression
                ;

            numberLiteral.Rule = new Irony.Parsing.NumberLiteral("numberLiteral", NumberOptions.Default, (context, parseNode) => parseNode.AstNode = (decimal)parseNode.Token.Value);

            binaryOperator.Rule = ADD_OP | SUB_OP | MUL_OP | DIV_OP | POW_OP;

            // operator precedences and associativities

            RegisterOperators(10, ADD_OP, SUB_OP);
            RegisterOperators(20, MUL_OP, DIV_OP);
            RegisterOperators(30, Associativity.Right, POW_OP);

            MarkPunctuation(LEFT_PAREN, RIGHT_PAREN);
        }
    }
}
```

Note that when defining your terminals and nonterminals (in Irony they are called bnfterms altogether) you have to implement the AST builder code as well (if you want to build an AST, of course).

Now there are several weak points here:

### Weak point #1: Indices
- We have to use indices to access child node in the parse tree. For a specific nonterminal the location of the child nodes in the parse tree has been already specified by the rule of this nonterminal.