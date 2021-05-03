# Exceptions in Neurolang

## NeurolangExceptions

API documentation is available [here](https://neurolang.github.io/gen_api/neurolang.exceptions.html#module-neurolang.exceptions)

#### `CouldNotTranslateConjunctionException(TranslateToNamedRAException)`

Neurolang query processor could not process conjunctive expression.

Example :

```python
e.PositiveReverseInferenceSegregationQuery[
    e.t, e.n, e.PROB(e.t, e.n)
] = (e.TopicAssociation(e.t, e.s) // e.SelectedStudy(e.s)) // (
    e.StudyMatchingNetworkQuery(e.s, e.n) & e.SelectedStudy(e.s)
)
```

#### `NegativeFormulaNotSafeRangeException(TranslateToNamedRAException)`

All the variable for a negative predicate have not been defined.

Example :

```python
e.StudyNotMatchingSegregationQuery[e.s, e.n] = (
    ~e.StudyMatchingNetworkQuery(e.s, e.n)
    & e.Network(e.n)
)
```


## Probabilistic Exceptions

#### `ForbiddenConditionalQueryNoProb(UnsupportedQueryError)`