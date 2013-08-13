Sarcasm is a framework based on Irony framework (https://irony.codeplex.com/). It provides the following features:
* Indexfree AST building using domain-grammar bindings.
* Typesafe grammar and typesafe AST building using domain-grammar bindings.
* Automatic unparse by the general unparser based on the domain bound grammar.

```
public abstract class Expression
{
}

public class BinaryExpression : Expression
{
    public Expression Term1 { get; set; }
    public BinaryOperator Op { get; set; }
    public Expression Term2 { get; set; }
}

public class UnaryExpression : Expression
{
    public UnaryOperator Op { get; set; }
    public Expression Term { get; set; }
}

public class NumberLiteral : Expression
{
    public decimal Value { get; set; }
}

public enum BinaryOperator
{
    Add,
    Sub,
    Mul,
    Div
}
```

```
var expression = new BnfiTermChoice<Expression>();
var binaryExpression = new BnfiTermRecord<BinaryExpression>();
var unaryExpression = new BnfiTermRecord<UnaryExpression>();
var numberLiteral = new BnfiTermRecord<NumberLiteral>();

var ADD_OP = TerminalFactoryS.CreateKeyTerm("+", BinaryOperator.Add);
var SUB_OP = TerminalFactoryS.CreateKeyTerm("-", BinaryOperator.Sub);
var MUL_OP = TerminalFactoryS.CreateKeyTerm("*", BinaryOperator.Mul);
var DIV_OP = TerminalFactoryS.CreateKeyTerm("/", BinaryOperator.Div);

var LEFT_PAREN = TerminalFactoryS.CreateKeyTerm("(");
var RIGHT_PAREN = TerminalFactoryS.CreateKeyTerm(")");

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

binaryOperator.Rule = ADD_OP | SUB_OP | MUL_OP | DIV_OP;

numberLiteral.Rule = TerminalFactoryS.CreateNumberLiteral().BindTo(numberLiteral, t => t.Value);

```
