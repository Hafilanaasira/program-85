# program-85
# Function to implement binary search
def binarySearch(numbers, low, high, x):
    if high >= low:
        mid = low + (high - low) // 2

        if numbers[mid] == x:
            return mid
        elif numbers[mid] > x:
            return binarySearch(numbers, low, mid - 1, x)
        else:
            return binarySearch(numbers, mid + 1, high, x)
    else:
        return -1

# Define the list
numbers
output
Sorted array: [1, 2, 4, 5, 6, 7, 9]
Search successful, element found at position 5
