Q1.
Two tests in tests/test_grades.py:
test_coefficients_are_used checks that coefficients change the result and that it is rounded to two decimals: (14×2 + 9×1) / 3 = 12.33.
test_pass_mark_is_inclusive checks that the pass mark is inclusive: exactly 10 is "validated", and 9.99 is "not validated".
test_invalid_values_are_rejected[-1]: Verifies that a negative grade (-1) is rejected with a ValueError.
If >= is changed to > in module_status: test_pass_mark_is_inclusive would fail because a grade of 10 would return "not validated" instead of "validated".

