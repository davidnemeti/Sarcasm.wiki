Sarcasm is a framework based on Irony framework (https://irony.codeplex.com/). It provides the following features:
* Indexfree AST building using domain-grammar bindings.
* Typesafe grammar and typesafe AST building using domain-grammar bindings.
* Automatic unparse by the general unparser based on the domain bound grammar.

`
            var expression = new BnfiTermChoice<Expression>();
            var binaryExpression = new BnfiTermRecord<BinaryExpression>();
            var unaryExpression = new BnfiTermRecord<UnaryExpression>();
            var numberLiteral = new BnfiTermRecord<NumberLiteral>();

            BnfiTermKeyTerm LEFT_PAREN = TerminalFactoryS.CreateKeyTerm("(");
            BnfiTermKeyTerm RIGHT_PAREN = TerminalFactoryS.CreateKeyTerm(")");

            expression.SetRuleOr(
                binaryExpression,
                unaryExpression,
                numberLiteral,
                LEFT_PAREN + expression + RIGHT_PAREN
                );

            binaryExpression.Rule =
                expression.BindTo(binaryExpression, t => t.Term1)
                + binaryOperator.BindTo(binaryExpression, t => t.Op)
                + expression.BindTo(binaryExpression, t => t.Term2)
                ;
`