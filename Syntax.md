    Code = Statement*;
    Statement = Assignment StatementEnd;
    Assignment = Identifier AssignmentOperator (DataType | Expression | ObjectDefinition | FunctionDefinition);
    StatementEnd = @";";
    Identifier = @"[a-zA-Z][a-zA-Z0-9]*";
    AssignmentOperator = @":";
    DataType = DataTypeInteger | DataTypeBoolean;
    Expression = DataType? PrefixOperator? (Identifier | Literal | FunctionCall | Expression Operator Expression) PostfixOperator?;´´