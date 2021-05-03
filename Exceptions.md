# Exceptions in Neurolang

## NeurolangExceptions

API documentation is available [here](https://neurolang.github.io/gen_api/neurolang.exceptions.html#module-neurolang.exceptions)

#### `RelationalAlgebraNotImplementedError(RelationalAlgebraError, NotImplementedError)`


#### `CouldNotTranslateConjunctionException(TranslateToNamedRAException)`

    This conjunctive formula could not be translated into an equivalent
    named relational algebra representation. This is probably because the
    formula is not in *modified relational algebra normal form*.

    See 5.4.7 from [1]_.

    Examples
    --------
    e.PositiveReverseInferenceSegregationQuery[
        e.t, e.n, e.PROB(e.t, e.n)
    ] = (e.TopicAssociation(e.t, e.s) // e.SelectedStudy(e.s)) // (
        e.StudyMatchingNetworkQuery(e.s, e.n) & e.SelectedStudy(e.s)
    )

    .. [1] S. Abiteboul, R. Hull, V. Vianu, Foundations of databases
        (Addison Wesley, 1995), Addison-Wesley.

#### `NegativeFormulaNotSafeRangeException(TranslateToNamedRAException)`

    This rule is not *range restricted* and cannot be solved in
    *nonrecursive datalog with negation*. One of the variables in this rule
    appears in a negated literal without also appearing in a non-negated 
    literal.

    A datalog rule composed of literals of the form R(v) or ¬R(v) is 
    *range restricted* if each variable x occurring in the rule occurs in at
    least one literal of the form R(v) (non-negated literal) in the rule body.
    See 5.2 from [1]_.

    Examples
    --------
    e.StudyNotMatchingSegregationQuery[e.s, e.n] = (
        ~e.StudyMatchingNetworkQuery(e.s, e.n)
        & e.Network(e.n)
    )    

    Variable `e.s` is present in the negated `e.StudyMatchingNetworkQuery`
    literal but is not present in a non-negated literal. A proper query body
    would be :

    e.StudyNotMatchingSegregationQuery[e.s, e.n] = (
        ~e.StudyMatchingNetworkQuery(e.s, e.n)
        & e.Study(e.s) & e.Network(e.n)
    )

    .. [1] S. Abiteboul, R. Hull, V. Vianu, Foundations of databases
        (Addison Wesley, 1995), Addison-Wesley.


#### `NegativeFormulaNotNamedRelationException(TranslateToNamedRAException)`

    This rule contains a negative literal R(v) which was not previously
    defined as a non-negated relation.

    Examples
    --------
    t[x, y] = r(x, y) & q(y, z)
    s[x, y, prob(x, y)] = ~t(x, x) & q(x, y)

## Probabilistic Exceptions

#### `ForbiddenConditionalQueryNoProb(UnsupportedQueryError)`