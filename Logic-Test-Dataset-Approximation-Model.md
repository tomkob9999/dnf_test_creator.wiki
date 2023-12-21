
# What is Logic Test Dataset Approximation Model? 

## The model is to reduce the dataset used to test logical expressions.  By using logical reasoning, the small number of datasets can virtually represent the full combinations, which is dataset obtained by selecting only the value adding rows.  The approach is to simulate lossy data compression techniques like FFT or PCA by abandoning less important data.
For example,

  There are 10 test cases Case 1 to 10.

  All of them have fair chance of passing.

  But Case 2-10 are high chance of passing if the Case 1 is passed and it is in the high ranked approximated test dataset.


***


# What is the General Approach?

## The general approach is to generate test datasets from a Boolean expression tat is composed on AND/OR.

![aaa](https://github.com/tomkob9999/dnf_test_creator/assets/96751911/75ce13d6-04fa-4a5e-94cc-6a150c0502cc)


***


# What is the Challenge?

## The challenge is that there are too many datasets created based on combinations of conditions.

* Boolean variables have only TRUE/FALSE values.

They increase exponentially - O(2^n).

    3 Boolean variables -> 8 cases

    20 Boolean variables -> 1048576 cases


***

# What Are the Assumptions?

## Assumptions:

### * Any if-else statements can be converted into Boolean expressions, and any Boolean expressions can be converted to DNF(Disjunctive normal form).
### * Some test case have more chance of succeeding if certain test datasets have already passed.

![aa2](https://github.com/tomkob9999/dnf_test_creator/assets/96751911/5b05479c-a25f-493d-be10-6aee4c6234fc)

***

# What Are the Approaches?

## Approaches:

### * Simplification and DNF conversion

_a | (a & b) -- Absorption Law ---> a_

_a & (b | (c | d) & e)) & f -- To DNF --> (a & b & f) | (a & c & e & f) | (a & d & e & f)_

### * Use the boundary approach so that true/false boundary cases are first derived as Rank 0 dataset.  Then the latter data are tagged higher ranks based on the distance from Rank 0 data.

Below is a sample test dataset of (a & b & c & d & e).  The full combinations of 32 rows exist.  6 rows have been selected as Rank 0 by the model (1 true in blue and 5 false in orange).  It shows that the selected 6 rows catches irregularity in all cases where the variables and the operators are permutated or reduced.

![aa5](https://github.com/tomkob9999/dnf_test_creator/assets/96751911/51ccae82-7a29-49c8-b236-2431c1a66f8d)

This can be viewed from the conditional probability perspective.  The true case tests for the false negative for each variable, and each false case tests for the false positive for each variable.  Thus, the remaining test are likely to be passed.

***

# What Are the Achievements?

## As a result, this model achieves:

### Only a small number of test datasets are created Rank 0, and they can cover full combinations of test datasets as long as no new variables are used.

_The number of test cases created with grow only linearly - O(n) - whereas Cartesian products increase exponentially.  Here are figures based on experiments._



![aa6](https://github.com/tomkob9999/dnf_test_creator/assets/96751911/0e293650-83e2-4b2f-b813-c7fb6bfb1988)


***
# Sample Result

## The sample result from the previous example:

### The input Boolean expression:

_a | ((b | c) & d) | ((e | f) & g) | (((h | j)) & k & l) | (o & p & b)_

### Output:

_Suggested True Test Cases - 8_

_--------_

_['a’],_ 
_['b', 'd’],_ 
_['c', 'd’],_ 
_['e', 'g’],_ 
_['f', 'g’],_ 
_['h', 'k', 'l’],_ 
_['j', 'k', 'l’],_ 
_['o', 'p']_

_Suggested False Test Cases - 14_

_--------_

_['b’],_ 
_['c’],_ 
_['d’],_ 
_['e’],_ 
_['f’],_ 
_['g’],_ 
_['h', 'k’],_ 
_['h', 'l’],_ 
_['j', 'k’],_ 
_['j', 'l’],_ 
_['k', 'l’],_ 
_['o’],_ 
_['p’],_ 
_[]_


***

# How Ranks Work?

### Rank 0 are made of true rows from simplified DNF and the false rows that are 1 condition missing from the true rows.  Rank 0 is considered minimal test dataset.

### Rank 1 are the dataset that were derived by mutating one variable from Rank 0.  Rank 1 is better to do unless there are many in the input Boolean expression, and the Rank 1 have too many rows to test.

### Rank 2 or above are also the dataset that were derived by mutating the dataset of 1 rank above.  These are less important as the rank is higher.


***
# Use Cases:

## Case when the actions are different for some conditions => Use IF-ELSE to the result of separate conditions.  The number of test datasets will linearly increase by adding up the number of conditions.

![aa4](https://github.com/tomkob9999/dnf_test_creator/assets/96751911/bcbbfb59-a4a0-4a77-aea1-ac2cebf1e7e9)

## Case when negative conditions exist with positive conditions for the same values.

(a & b) | (!a & c) -> (a & b) | (na & c)
***


Links to the automating implementation of this model

DNF_TestCreatorV2.py

https://github.com/tomkob9999/dnf_test_creator


Also, the regression version of this model is on the site.  The model generates the Boolean expression from the input datasets instead.

DNF_RegressionSolveV2.py