# Maximum-Subarray-Analysis-Time-Series-Anomaly-Detection
Definition of the problem: 
Problem: Time-Series Anomaly Detection (The Maximum Subarray Problem)
In data mining and cybersecurity, detecting sudden spikes in time-series data is a critical real-life problem. Whether analyzing a massive log of network traffic volume to detect a coordinated DDoS attack, or parsing high-frequency stock market deltas for sudden volatile events, the core computational challenge is the same: finding the contiguous sub-sequence within a one-dimensional array of numbers that has the largest sum.  
To solve this problem and evaluate algorithmic efficiency, we will implement two algorithms Divide and Conquer and Kadane’s Algorithm.
How the Divide and Conquer Algorithm Solves It: This approach solves the problem by recursively breaking the massive dataset into smaller, manageable halves. It calculates the maximum subarray in the left half, the right half, and the segment crossing the midpoint. By comparing these three values, it merges the results to find the global maximum, showcasing how complex datasets can be split and processed independently.
How Kadane’s Algorithm (Dynamic Programming) Solves It: This approach solves the problem in a single linear pass by iteratively evaluating whether it is mathematically better to append the current data point to an existing anomalous trend, or to start a new trend altogether. By storing the maximum sum so far to solve overlapping subproblems, it avoids redundant calculations and highly optimizes the search process.


Time and Space Complexity Comparison:
Divide and Conquer Complexity
For the Divide and Conquer approach, the time complexity is universally O(n log n) across the best, average, and worst-case scenarios. This consistency occurs because the algorithm mechanically divides the array in half at every step resulting in (log n) levels of recursion and performs a linear O(n) scan across the midpoint at each level. It does this regardless of whether the initial data is already sorted or entirely random. The space complexity for this approach is O(log n). While it does not create duplicate arrays, it requires auxiliary memory to maintain the recursive call stack during execution.
Kadane's Algorithm Complexity
In contrast, Kadane's Algorithm offers a highly optimized time complexity of O(n) for its best, average, and worst-case scenarios. Because it utilizes dynamic programming to track the local maximum at each position, it solves the problem in exactly one linear pass through the dataset. There are no nested loops or recursive divisions required. Furthermore, its space complexity is strictly O(1), representing constant auxiliary space. It achieves this remarkable memory efficiency because it only needs to update a few integer variables in memory (such as the running sum and the maximum sum found so far), meaning its memory footprint does not scale up as the input dataset grows larger.

When evaluating the theoretical performance of both algorithms, Kadane's Algorithm demonstrates a clear advantage in both execution speed and memory management across all scenarios.
