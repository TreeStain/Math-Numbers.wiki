# Prime Numbers
A prime number (or a prime) is a natural number greater than 1 that has no positive divisors other than 1 and itself. [Learn more here](https://en.wikipedia.org/wiki/Prime_number). Prime numbers will never be even or be multiples of 5 in the exception of 2 and 5. This makes calculating prime numbers fairly easy with a small program.

***

# pyrimitive.py
Is a 1 hour project that, given a start and capping number, works out all prime numbers in a range of the start and cap. Not only can you see this method of calculating prime numbers in [pyrimitive.py](https://github.com/RGSStudios/Math-Numbers/blob/master/Projects/pyrimitive.py) you can also see it in [PrimitivePythagTriad.py](https://github.com/RGSStudios/Math-Numbers/blob/master/Projects/PrimitivePythagTriad.py).

The program first starts by getting the starting and cap numbers as well as initializing the results count. It then proceeds to start a loop for a range from the starting and cap numbers and test if the number can easily be divisible by 2 or 5. If it can the program `continue` else the program will `pass`. The program will then start an inner loop from a range of the starting number to the current working number and test how many numbers divide easily into it. If the number of primes is 1 (Not including itself) then it will display the current working number as a prime number and increment results.
***
