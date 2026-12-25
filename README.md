# DSA-DSA 

# 1. Contains Duplicate
# Time: O(n) | Space: O(n)

# Python
def contains_duplicate(nums: list[int]) -> bool:
    return len(set(nums)) < len(nums)

# Javascript 
function containsDuplicate(nums) {
  return new Set(nums).size < nums.length;
}
