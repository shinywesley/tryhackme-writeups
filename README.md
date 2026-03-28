# Cryptosystem Write-up (TryHackMe)

## Overview

In this challenge, we are given an RSA setup and a ciphertext. The goal is to recover the private key and decrypt the flag.

## What’s wrong

The code generates two primes:

* `p` is a random prime
* `q` is the next prime after `p`

This means `p` and `q` are very close to each other. That makes RSA weak because it becomes easy to factor `n`.

## How I solved it

Since `p` and `q` are close, I used Fermat’s factorization method. This works well when the two primes are close in value.

The idea is to write:
n = p × q = a² − b²

Then:

* Start from `a = ceil(sqrt(n))`
* Keep increasing `a` until `a² − n` is a perfect square
* Once found:

  * p = a − b
  * q = a + b

After getting `p` and `q`, I computed:

* φ(n) = (p − 1)(q − 1)
* d = modular inverse of e mod φ(n)

Then I decrypted the ciphertext using:
m = c^d mod n

Finally, I converted the result back to text to get the flag.

## Flag

THM{Just_s0m3_small_amount_of_RSA!}

## Conclusion

This challenge shows that RSA is insecure if the primes are too close together. Proper random prime generation is important.
