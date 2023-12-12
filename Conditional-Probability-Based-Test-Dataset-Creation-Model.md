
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





