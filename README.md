# NullShift-Encryption <img src="NullShift-Encryption_icon.png" alt="NullShift Logo" width="40" height="40">
custom Encryption, Decryption and KeyGenerator
the Encryption can be used to Decryption and the other way around
and Encryption and Decryption are just copied and pasted

how this works made fast and simple

key
  makes a base var of all char codes
  key uses that base by picking a random index
  with index adds it to key and deletes it

encryption
  splits input into a array
  loops the arrays values
    it will take the value turn it into a char code
    with that char code any math can be done on it
    gets modded so doesn't go over 65535
    then that index is found in key
    that key value is added to a array
  that array is the output

decryption
  loops the input array values
    finds the values in key for index
    index has reversed math done from encryption
    index get modded by 65535 and if under 0 loops from top
    index gets added to output string
  output is the output

there was help from ai for file loading, saving, the long mod and 2D array structure
i needed this help since i learned javascript within a few weeks without much ai help
and i'm learning github's space
