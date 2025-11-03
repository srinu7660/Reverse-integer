# Reverse-integer
class Solution(object):     def reverse(self, x):         INT_MAX = 2**31 - 1  # 2147483647         INT_MIN = -2**31     # -2147483648          sign = -1 if x &lt; 0 else 1         x_abs = abs(x)         rev = 0
