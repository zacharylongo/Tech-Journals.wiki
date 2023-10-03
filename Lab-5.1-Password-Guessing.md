# Lab 5.1: Password Guessing

## Notes

***
First step  was to nslookup my taget

* `nslookup 10.0.5.21 10.0.5.22`

Then I used `cewl` to craw each biography to generate a wordlist.

`sudo cewl -d 1 http://10.0.5.21/bios/{Insert member here} | grep '^[A-Z]' >> {Insert member here}_long.txt

* After this I used rsmangler to mangle the short wordlist.

`rsmangler --file {Insert member here}_short.txt -x 12 -m 9 -l -s -e -i -p -u -a --output {MEMBER}_mangled.txt

As a note,
* -x = max word length
* -m = minimum word length
* -l = lowercase word
* -s = uppercase word
* -e = add “ed” to the end of the word
* -i = add “ing: to the end of the word
* -p = permatate all of the words
* -u = uppercase word
* -a = create an acronym based on all the neted words in order and add that word to the list
* –file = input file
* –output = file to output