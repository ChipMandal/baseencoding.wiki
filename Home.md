# Summary

BaseEncodings encodes binary data into printable characters. A popular encoding scheme is Base64 which encodes 6 bits of binary data into 1 printable character (8 bits). 

This project provides a two encodings **Base94** and **Base91**. Both of these encode 13 bits of data into 2 printable characters ( 16 bits ). 

# Usage 

The library is pretty simple to use.

## Encoding
The following code creates random bytes and encodes them. You can encode any sized byte array.

```
byte[] bytes = new byte[length];        
random.nextBytes(bytes);
String encodedString = BaseEncodings.base94().encodeString(bytes)
```
## Decoding
To get the bytes back, use `decodeString()`
```
byte[] decodedBytes = BaseEncodings.base94().decodeString(encodedString)
```



