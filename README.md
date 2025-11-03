class Solution(object):
    def reverse(self, x):
        sign = -1 if x < 0 else 1
        x = abs(x)
        rev = 0
        INT_MAX = 2**31 - 1
        INT_MIN = -2**31
        while x != 0:
            digit = x % 10
            x //= 10
            if rev > INT_MAX // 10 or (rev == INT_MAX // 10 and digit > INT_MAX % 10):
                return 0
            rev = rev * 10 + digit
        return sign * rev
