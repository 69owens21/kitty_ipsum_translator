Kitty Ipsum Translator
Description
This project is a command-line text processing utility built with Bash. It analyzes "Kitty Ipsum" text files to generate detailed file statistics and uses a custom bash script to translate feline-themed placeholder text into "Doggy Ipsum."

The project demonstrates the practical use of core Linux command-line tools, input/output redirection, and regular expressions.

Features
Text Analysis: Uses wc and grep to calculate line counts, word counts, character counts, and specific word frequencies, outputting the data into a compiled kitty_info.txt report.

Automated Translation: Uses sed to perform complex find-and-replace operations, swapping words like "catnip" for "dogchow", "meow" for "woof", and "cat" for "dog".

Flexible Input: The translate.sh script accepts input both as a command-line argument and via standard input redirection.

Files Included
kitty_ipsum_1.txt & kitty_ipsum_2.txt: The original source text files.

translate.sh: The executable Bash script that performs the text translation.

kitty_info.txt: The generated metadata and statistics report.

doggy_ipsum_1.txt & doggy_ipsum_2.txt: The final translated output files.

script.sh: A helper bash script used for variable testing and standard input handling.

Usage
You can run the translator script by passing a file as an argument:

Bash
./translate.sh kitty_ipsum_1.txt > doggy_ipsum_1.txt
Alternatively, you can redirect a file into the script's standard input:

Bash
./translate.sh < kitty_ipsum_2.txt > doggy_ipsum_2.txt
Author
Gracie Owens

