
# What is Conditional Probability Based Test Dataset Creation Model? 

## The model is to apply conditional probability to limit the number of logical test datasets.  By using the conditional probability, the small number of datasets can cover most of Cartesian product patterns and probably all the realistic test scenarios.

* Cartesian product means all the combinations (like SQL JOIN without connecting keys)

For example,
  There are 10 test cases Case 1 to 10.
  All of them have 90% cancer of testing.
  But Case 2-20 Mau pass 99.5% if Case 1 is passed already.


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

What Are the Assumptions?# 

Assumptions:## 

### * Any if-else statements can be converted into Boolean expressions, and any Boolean expressions can be converted to DNF(Disjunctive normal form).
### * Some test case have more chance of succeeding if certain test cases have already passed.

![aa2](https://github.com/tomkob9999/dnf_test_creator/assets/96751911/5b05479c-a25f-493d-be10-6aee4c6234fc)

***




