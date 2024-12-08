### F. Compiling and running test cases and fixing failures.

Upon running the test cases, I received 5 failures out of 9 testcases. These include,
- testAverageSingleElementArray()
- testAverageK1()
- testAverageKEqualList()
- testAverageKOverList()
- testAverageKOneLessList()

These tests failed because the average class' for loop iterated starting from 1 to less than the value n, which means that when determining the average, the program skips the first index in the array since the array index in Java starts at 0 and not 1. The code looks like `for(int i = 1; i < n; i++)` on line 8. To fix this, instead of instantiating i to 1, it must be instantiated to 0. The corrected code looks like `for(int i = 0; i < n; i++)` on line 8. This causes all 9 test cases to pass.
