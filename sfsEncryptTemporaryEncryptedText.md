This script takes two values and uses openssl to return a single encrypted value. This is used to store sensitive data that users may not want others to be seen and then destroyed. This will take any password, but it is recommended to use the systems 32 digit random password generator for safe storage and retrieval. 


* -t text to pass to the encryption routine
* -p password that is used to encrypt the text that is supplied

Returns

an encrypted form of the text value that is passed into the script. 