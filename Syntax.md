    Code = 
        Statement*;

    Statement = 
        Assignment 
        StatementEnd;

    Assignment = 
        Identifier 
        AssignmentOperator 
        AssignmentValue;

    StatementEnd = 
        @";";

    Identifier = 
        @"[a-zA-Z][a-zA-Z0-9]*";

    AssignmentOperator = 
        @":";

    AssignmentValue = 
        DataType
        | ObjectDefinition 
        | DimensionDefinition 
        | FunctionDefinition 
        | Expression;

    ObjectDefinition = 
        ObjectionDefinitionBegin 
        Assignment* 
        ObjectionDefinitionEnd;

    DimensionDefinition = 
        ArrayDefinition 
        | VectorDefinition 
        | ListDefinition 
        | DictionaryDefinition;

    FunctionDefinition = 
        DataType? 
        ArgumentListDefinition 
        (
            (
                ReturnKeyword 
                Expression 
            )
            | FunctionBody
        );

    Expression = 
        DataType? 
        (
            Value 
            | SubExpression
        );

    ObjectionDefinitionBegin = 
        @"\{";

    ObjectionDefinitionEnd = 
        @"\}";

    VectorDefinition = 
        VectorDefinitionOperator 
        ArrayDefinition?;

    ListDefinition = 
        ListSizeDefinition 
        ArrayDefinition?;

    DictionaryDefinition = 
        DictionaryTypeDefinition 
        DataType?;

    DataType = 
        IntegerDataType 
        | BooleanDataType 
        | StringDatatype 
        | Identifier;

    ArgumentListDefinition = 
        ArgumentListBegin 
        ArgumentList 
        ArgumentListEnd;

    ReturnKeyword = 
        @"return";

    FunctionBody = 
        FunctionBodyBegin 
        (
            Statement 
            | ReturnStatement
        )* 
        FunctionBodyEnd;

    Value = 
        Identifier 
        | Literal 
        | (
            PrefixOperator? 
            Value 
            PostfixOperator?
        ) 
        | (
            Value 
            Operator 
            Value
        );

    SubExpression = 
        SubExpressionBegin 
        Expression 
        SubExpressionEnd;

    VectorDefinitionOperator = 
        @"\[\]";

    ArrayDefinition = 
        DataType? 
        ArrayDefinitionValue;

    ListSizeDefinition = 
        ArrayOperatorBegin 
        Value 
        ArrayOperatorEnd;

    DictionaryTypeDefinition = 
        ArrayOperatorBegin 
        DataType 
        ArrayOperatorEnd;

    IntegerDataType = 
        "int";

    BooleanDataType = 
        "bool";

    StringDatatype = 
        "string";

    ArgumentListBegin = 
        @"\(";

    ArgumentList = 
        Assignment 
        | 
        (
            ArgumentListSeparator 
            ArgumentList
        );

    ArgumentListEnd = 
        @"|)";

    FunctionBodyBegin = 
        @"\{";

    ReturnStatement = 
        ReturnKeyword 
        Expression? 
        StatementEnd;

    FunctionBodyEnd = 
        @"\}";

    Literal = 
        IntegerLiteral 
        | BooleanLiteral 
        | StringLiteral;

    PrefixOperator = 
        MinusSign 
        | PlusSign 
        | IncrementOperator 
        | DecrementOperator 
        | LogicalNotOperator 
        | BitwiseNotOperator;

    PostfixOperator = 
        IncrementOperator 
        | DecrementOperator;

    Operator = 
        AddictionOperator 
        | SubtractionOperator 
        | MultiplicationOperator 
        | DivisionOperator 
        | ModuloOperator 
        | ComparisonOperator 
        | LogicalOperator 
        | BitwiseOperator;

    SubExpressionBegin = 
        @"(";

    SubExpressionEnd = 
        @")";

    ArrayDefinitionValue = 
        Value 
        | 
        (
            Value 
            ArrayDefinitionSeparator 
            ArrayDefinitionValue
        );

    ArrayOperatorBegin = 
        @"\[";

    ArrayOperatorEnd = 
        @"\]";

    ArgumentListSeparator = 
        @",";

    IntegerLiteral = 
        @"-?[0-9]+";

    BooleanLiteral = 
        BooleanLiteralTrue 
        | BooleanLiteralFalse;

    StringLiteral = 
        @"\"([^\\]|\\\")*\"";

    MinusSign = 
        @"-";

    PlusSign = 
        @"+";

    IncrementOperator = 
        @"++";

    DecrementOperator = 
        @"--";

    LogicalNotOperator = 
        @"!";

    BitwiseNotOperator = 
        @"~";

    AddictionOperator = 
        @"+";

    SubtractionOperator = 
        @"-";

    MultiplicationOperator = 
        @"\*";

    DivisionOperator = 
        @"\/";

    ModuloOperator = 
        @"%";

    ComparisonOperator = 
        EqualOperator 
        | NotEqualOperator 
        | GreaterThanOperator 
        | LessThanOperator 
        | GreatThanOrEqualOperator 
        | LessThanOrEqualOperator;

    LogicalOperator = 
        LogicalAndOperator 
        | LogicalOrOperator;

    BitwiseOperator = 
        BitwiseAndOperator 
        | BitwiseOrOperator 
        | BitwiseXorOperator 
        | BitwiseLeftShiftOperator 
        | BitwiseRightShiftOperator;

    ArrayDefinitionSeparator = 
        @",";

    BooleanLiteralTrue = 
        @"true";

    BooleanLiteralFalse = 
        @"false";

    EqualOperator = 
        @"==";

    NotEqualOperator = 
        @"!=";

    GreaterThanOperator = 
        @">";

    LessThanOperator = 
        @"<";

    GreatThanOrEqualOperator = 
        @">=";

    LessThanOrEqualOperator = 
        @"<=";

    LogicalAndOperator = 
        @"\&\&";

    LogicalOrOperator = 
        @"\|\|";

    BitwiseAndOperator = 
        @"\&";

    BitwiseOrOperator = 
        @"\|";

    BitwiseXorOperator = 
        @"\^";

    BitwiseLeftShiftOperator = 
        @"<<";

    BitwiseRightShiftOperator = 
        @">>";