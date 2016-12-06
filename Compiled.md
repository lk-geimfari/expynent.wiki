Here you can read how to use compiled patterns form `expynent`


Below you can see examples, that illustrate a basic of expynent.

```python
>>> import expynent
>>> from expynent.compiled import *

>>>  credit_cards = (
    '3519 2073 7960 3241',
    '3519-2073-7960-3241',
    '3519207379603241'
)

>>> for card in credit_cards:
        if CREDIT_CARD.match(card):
            print('Valid')
        else:
            print('Invalid')

# Output: 
Valid
Valid
Valid

```

```python
>>> import expynent
>>> from expynent.compiled import *

slug = 'some-great-slug'

if SLUG.match(slug):
    print('Valid')
else:
    print('Invalid')

# Output: 
Valid
```

So, just import pattern that you want to use ant use `math()` method.



