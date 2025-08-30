# LCM-Least-Common-Multiple-of-Two-Numbers
given two integers, N and M. Your task is to find the Least Common Multiple (LCM) of these two numbers. The LCM of two integers is the smallest positive integer that is divisible by both N and M.
import math
N, M = 4, 6
lcm = N // math.gcd(N, M) * M
print(lcm) 
