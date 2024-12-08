### C. Identify and specify the partitions and generate partition test cases.

**`k` Partitions:**
- Partition 1: **k <= 0:** No subset of array selected
- Partition 2: **0 < k < list.length:** A subset of array `list` averaged
- Partition 3: **k >= list.length:** Entire array `list` is averaged

**`list` Partitions:**
- Partition 4: **list.length = 0:** Empty array `list`.
- Partition 5: **list.length > 0:** Non-empty array `list`.

**Partition Test Cases**
| Test Case | Scenario | Input | Expected Output |
| --- | --- | --- | --- |
| TC 1 (Partition 1) | k <= 0 | list = {1, 2, 3, 4}; <br> k = 0; | return average = 0; |
| TC 2 (Partition 2) | 0 < k < list.length | list = {4, 2, 6, 1}; <br> k = 2; | return average = 3; |
| TC 3 (Partition 3) | k >= list.length | list = {3, 5, 7}; <br> k = 5; | return average = 5; |
| TC 4 (Partition 4) | list.length = 0 | list = {}; <br> k = 5; | return average = 0; |
| TC 5 (Partition 5) | list.length > 0 | list = {2, 4, 6}; <br> k = 3; | return average = 4; |