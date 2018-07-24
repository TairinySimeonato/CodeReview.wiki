# Serialization and Deserialization

Object transferring or turning into a **byte stream** or ** structured text**. 
It is used to save or persist the state of the object, when moved accross a network, for example. 
The reverse process (turning that byte stream into an object again) is called deserialisation.

If you take unstrusted user input, without properly validating that and allow this input to be deserialized 
from byte stream back to object, an attacker is able to maliciously input data, and when deserialized that could cause major damage, such as RCE, DoS and authentication bypass. 



# Resources
* https://www.youtube.com/watch?v=nkTBwbnfesQ
* https://www.acunetix.com/blog/articles/what-is-insecure-deserialization/