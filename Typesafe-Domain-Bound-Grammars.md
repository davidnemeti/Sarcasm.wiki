Now that we have eliminated the indices, let's try to make our grammar typesafe. To do that we introduce concept of *typesafe domain-grammar binding*.

A **typesafe domain-grammar binding** is a domain-grammar binding which is typesafe. It assures that the type of the bound bnfterm matches the type of the member it is bound to, and assures that the result of the binding is inside the righ side of the rule of such a bnfterm which bnfterm's type matches the declaring type of the bound member.

A grammar is a **typesafe domain-bound grammar** if it uses typesafe domain-grammar bindings.

Here is the improved version of the typeless domain-bound grammar, which is now a typesafe domain-bound grammar using Sarcasm typesafe domain-grammar bindings:

```
using System;
using Irony;
using Irony.Ast;
using Irony.Parsing;
using Sarcasm;
using Sarcasm.GrammarAst;
using Sarcasm.Parsing;

using D = MyExpression.DomainDefinitions;

namespace MyExpression
{
    public class TypesafeGrammar : Sarcasm.GrammarAst.Grammar<D.Expression>
    {
        public TypesafeGrammar()
            : base(new MyExpression.Domain())    // the grammar needs the domain specific settings while building the AST
        {
            var TerminalFactoryS = new TerminalFactoryS(this);

            // definitions of nonterminals
            
            var expression = new BnfiTermChoice<D.Expression>();
            var binaryExpression = new BnfiTermRecord<D.BinaryExpression>();
            var numberLiteral = new BnfiTermRecord<D.NumberLiteral>();
            var binaryOperator = new BnfiTermChoice<D.BinaryOperator>();

            // definitions of terminals

            var ADD_OP = TerminalFactoryS.CreateKeyTerm("+", D.BinaryOperator.Add);
            var SUB_OP = TerminalFactoryS.CreateKeyTerm("-", D.BinaryOperator.Sub);
            var MUL_OP = TerminalFactoryS.CreateKeyTerm("*", D.BinaryOperator.Mul);
            var DIV_OP = TerminalFactoryS.CreateKeyTerm("/", D.BinaryOperator.Div);
            var POW_OP = TerminalFactoryS.CreateKeyTerm("^", D.BinaryOperator.Pow);

            var LEFT_PAREN = TerminalFactoryS.CreateKeyTerm("(");
            var RIGHT_PAREN = TerminalFactoryS.CreateKeyTerm(")");

            // syntax rules

            // Types of bfnterms at the right side of this rule should be equal to or inherited from
            // the type of expression (D.Expression). Due to C# language limitations the SetRuleOr method
            // must be used instead of the Rule property in order to support inheritance.
            expression.SetRuleOr(
                binaryExpression,
                numberLiteral,
                LEFT_PAREN + expression + RIGHT_PAREN
                );

            binaryExpression.Rule =
                expression.BindTo(binaryExpression, t => t.Term1)
                + binaryOperator.BindTo(binaryExpression, t => t.Op)
                + expression.BindTo(binaryExpression, t => t.Term2)
                ;

            numberLiteral.Rule = TerminalFactoryS.CreateNumberLiteral().BindTo(numberLiteral, t => t.Value);

            binaryOperator.Rule = ADD_OP | SUB_OP | MUL_OP | DIV_OP | POW_OP;

            // operator precedences and associativities
            
            RegisterOperators(10, ADD_OP, SUB_OP);
            RegisterOperators(20, MUL_OP, DIV_OP);
            RegisterOperators(30, Associativity.Right, POW_OP);
        }
    }
}
```

Note that the followings all result in compile time errors:

```
binaryExpression.Rule =
    // type of binaryOperator (D.BinaryOperator) does not match with the type of D.BinaryExpression.Term1 (D.Expression)
    binaryOperator.BindTo(binaryExpression, t => t.Term1)
    
    + binaryOperator.BindTo(binaryExpression, t => t.Op)
    + expression.BindTo(binaryExpression, t => t.Term2)
    ;

binaryExpression.Rule =
    // D.Expression does not have a member with name "Term1"
    expression.BindTo(expression, t => t.Term1)
    
    + binaryOperator.BindTo(binaryExpression, t => t.Op)
    + expression.BindTo(binaryExpression, t => t.Term2)
    ;

// declaring type of D.BinaryExpression.Term1 (D.BinaryExpression) does not match with
// the type of numberLiteral (D.NumberLiteral)
numberLiteral.Rule = TerminalFactoryS.CreateNumberLiteral().BindTo(binaryExpression, t => t.Term1);

expression.SetRuleOr(
    // type of binaryOperator (D.BinaryOperator) does not match with the type of expression (D.Expression)
    binaryOperator,
    
    binaryExpression,
    numberLiteral,
    LEFT_PAREN + expression + RIGHT_PAREN
    );
```

So we added typesafety as well. Now we have to talk about the certain types of bnfterms is Sarcasm, which has been deliberetaly avoided in order to concentrate on the main goals. If you are interested, continue with [[BnfTerms in Sarcasm]].
