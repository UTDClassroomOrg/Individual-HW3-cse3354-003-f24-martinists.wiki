### B. Generate functional test case based on functional description.

int[] list = A_1, A_2, ... , A_m; // (m is length of list)
<br> int k;
| Test Case | Scenario | Input | Expected Output |
| --- | --- | --- | --- |
| TC 1 | Empty List | list = {}; <br> k = 1; | return average = 0; |
| TC 2 | `k` is negative or 0 | list = {1, 2, 3 , 4}; <br> k = -1; | return average = 0; |
| TC 3 | `k` within list length| list = {3, 5, 6 , 7}; <br> k = 2; | return average = 4; //(3 + 5)/2 |
| TC 4 | `k` over list length | list = {2, 4, 3, 5, 7}; <br> k = 9; | return average = 4; //(2 + 4 + 3 + 5 + 7)/5 |