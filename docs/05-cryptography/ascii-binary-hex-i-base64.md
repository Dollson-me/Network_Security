# ASCII, binary, hex i Base64

ASCII przypisuje znakom wartości liczbowe; znak `a` ma wartość dziesiętną 97, binarną `01100001`, szesnastkową `61`. UTF-8 koduje znaki Unicode w zmiennej liczbie bajtów. Base64 przedstawia bajty alfabetem 64 znaków: `ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/`. Łączy 3 bajty w 24 bity, dzieli na cztery grupy po 6 bitów, a niepełny blok uzupełnia `=`. Base64 nie używa tajnego klucza.

```python
import base64

data = input('Podaj tekst: ')
encoded_bytes = base64.b64encode(data.encode('utf-8'))
encoded_str = encoded_bytes.decode('utf-8')
print(encoded_str)
decoded_bytes = base64.b64decode(encoded_str)
print(decoded_bytes.decode('utf-8'))
```

[← Dział Practical Cryptography](index.md)
