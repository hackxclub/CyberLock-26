Type of Question
OSINT (Open Source Intelligence) & Cryptography This challenge is a "targeted password cracking" task. It requires the player to gather biographical data about a target to narrow down a massive search space into a manageable list of custom-generated passwords.

Marie Selenosia, the owner of L'Atelier de Fleurs in Pondicherry, has been locked out of her GitHub repository where she stores her shop's automated irrigation scripts. After a recent "system scare," she realized her password manager was partially corrupted.
She managed to recover a single MD5 hash from a backup file. She only remembers that she used a combination of her pet's name,birth year and some special character. She thought it would be safe as it was more than 8 characters
 

email: marieselenosia150685@gmail.com
MD5 Hash:69b5bac9f08d1efbdd550885fd91d7da
Log into her Github to find the flag

How to Solve the Question
Step 1: Information Gathering
Analyze the provided text files and social media persona to extract key variables:

Pet Name: Poppy

Birth Year: 1985

Special Character Hint: The README mentioned "sandwiching" data between symbols.

Step 2: Pattern Hypothesis
Based on the "sandwich" hint, we can assume the special characters are at the start and end of the string. Common special characters include !, @, #, and $.

Possible permutations:

#Poppy1985#

#1985Poppy#

!Poppy1985!

*1985Poppy*

Step 3: Cryptographic Verification
Using a tool like Hashcat, John the Ripper, or an online MD5 decrypter/generator, test the hypothesized strings against the target hash: 89601f7063f27129596350d7500171a8.

Python Script Verification:

Python
import hashlib

# Testing the "Sandwich" hypothesis
target_hash = "89601f7063f27129596350d7500171a8"
guess = "#1985Poppy#"

if hashlib.md5(guess.encode()).hexdigest() == target_hash:
    print(f"Match found! The password is: {guess}")
Step 4: Decoding
The string !1985Poppy! produces the exact hash provided in the challenge.

Step 5: Logging in to GitHub
The password is used for GitHub and then there is a private repository in which the file has the flag

Final Flag
CTF{L'Atelier de Fleurs}
