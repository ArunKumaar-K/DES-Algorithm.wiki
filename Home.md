AIM:
To implement DES algorithm in Java.
ALGORITHM:
Step 1: Start the program.
Step 2: Declare the required header files and required variables.
Step 3: Read the plain text from user to encrypt and read the choice from user.
Step 4: Process the key. Get a 64-bit key from the user. (Every 8th bit (the least 
significant bit of each byte) is considered a parity bit. For a key to have correct 
parity, each byte should contain an odd number of "1" bits.) This key can be 
entered directly, or it can be the result of hashing something else. There is no 
standard hashing algorithm for this purpose.
Step 5: Calculate the key schedule. Perform the following permutation on the 64-bit 
key. (The parity bits are discarded, reducing the key to 56 bits. Bit 1 (the most 
significant bit) of the permuted block is bit 57 of the original key, bit 2 is bit 
49, and so on with bit 56 being bit 4 of the original key.)