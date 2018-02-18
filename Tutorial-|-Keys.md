Currently, there are only two functions for key management.

1. To generate random public key/secret key pair
```python
>>> secret_key, public_key = stellar.random_keypair()
```

2. Get account it, given secret key
```python
>>> stellar.account_from_secret('SAR7W5GCSTLJKJOGEMHRQHR2ME3SJAQF424DTRNWSYUU2E7IJOFPRYPS')
'GB5LRQACGSARBWN4RLMZJLB7FLYMUHPYWRK3ASQG4TR66XWMDROKLKF5'
```