# remove-duplicates-from-sorted-list

[Practice problem](https://leetcode.com/problems/remove-duplicates-from-sorted-list/)

**Accepted** · LeetCode · Java · 2026-12-22

## Approach

Scan the sorted list once. When adjacent values match, unlink the second node and keep the current pointer in place to handle longer runs. This uses constant extra space.

## Verification

Accepted by LeetCode. Submission [2222745787](https://leetcode.com/problems/remove-duplicates-from-sorted-list/submissions/2222745787/).
