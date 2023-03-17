The sketches for prime number calculations are:
* HelloPrimeInt
* HelloPrimeIntM4
* HelloPrimeIntM7
* HelloPrimeLong
* HelloPrimeLongM4
* HelloPrimeLongM7

## HelloPrimeInt

```
void SieveOfEratosthenes(int n)
{
  // Create a boolean array "prime[0..n]" and initialize
  // all entries it as true. A value in prime[i] will
  // finally be false if i is Not a prime, else true

  bool prime[n+1];                    // allocate storage for the flags
  memset(prime, true, sizeof(prime)); // initialize all storage

  for (int p = 2; p*p <= n; p++)    // iterate through range
  {
    if (prime[p] == true)           // If flag is unchanged, then the index is a prime number
    {
      for (int i = p*2; i <= n; i += p) // all multiples of a prime number cannot be prime numbers
        prime[i] = false;
    }
  }
}
```


## HelloPrimeIntM4

## HelloPrimeIntM7

## HelloPrimeLong

```
void SieveOfEratosthenes(long n)
{
  // Create a boolean array "prime[0..n]" and initialize
  // all entries it as true. A value in prime[i] will
  // finally be false if i is Not a prime, else true

  bool prime[n+1];                    // allocate storage for the flags
  memset(prime, true, sizeof(prime)); // initialize all storage

  for (long p = 2; p*p <= n; p++)    // iterate through range
  {
    if (prime[p] == true)           // If flag is unchanged, then the index is a prime number
    {
      for (long i = p*2; i <= n; i += p) // all multiples of a prime number cannot be prime numbers
        prime[i] = false;
    }
  }
}
```


## HelloPrimeLongM4

## HelloPrimeLongM7