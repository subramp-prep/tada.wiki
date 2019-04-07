## String hashing

``` python

def stringHash(s):

    p = 31
    m = 1e9+9
    hash_value=0
    p_pow = 1

    for c in s:
        hash_value = (hash_value + (ord(c) - ord('a')+1) * p_pow) % m
        p_pow = (p_pow*p) % m

    return hash_value

```