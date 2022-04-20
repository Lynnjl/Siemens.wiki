There are _n_ jobs and _m_ machines. Each job _i_ comprises  _n_i_ operations{_o_i1,o_i2,o_i3,…o_in_i_}. Each operation _o_ik_ can be processed by only one machine from the candidate machine set _A_ik_. The assumptions of the problem are as follows:
1 Each machine can be used at time zero;
2 Each job can be process at time zero;
3 Each machine can process only one operation at a time;
4 Once an operation starts on a machine, it can't be interrupted;
5 The sequences of operations  for all jobs are prespecified;
6  Neither due dates nor release times are specified.
7 The transportation times among machines are not considered.
8 All machines are not always identical.

The problem aims to minimize the make span, maximize the machine workload and total machine workload.  Thus you should give thesequence of the jobs and operations for each machine and compute the total make span.

Dataset：

6   6   1

6   1   3   1   1   1   3   1   2   6   1   4   7   1   6   3   1   5   6

6   1   2   8   1   3   5   1   5   10  1   6   10  1   1   10  1   4   4

6   1   3   5   1   4   4   1   6   8   1   1   9   1   2   1   1   5   7

6   1   2   5   1   1   5   1   3   5   1   4   3   1   5   8   1   6   9

6   1   3   9   1   2   3   1   5   5   1   6   4   1   1   3   1   4   1

6   1   2   3   1   4   3   1   6   9   1   1   10  1   5   4   1   3   1

The first row represents  there are 6 jobs and 6 machines, 1 machine per operation

The second row denotes that job 1 has 6 operations. The following (1 3 1 ) denotes that the first operation can be processed by1 machine, and the machine index is 3 with processing time 1.
