
# Password Cracking

## cewl
Syntax: `cewl [URL] -w [new wordlist file]`
* `-m`:  minimum word length

## rsmangler
* Command used in Lab 4-1: `rsmangler -f [wordlist file] -o [output file] -m 9 -x 12 -p -c -l -s -e -i -a`
* Including arguments **disables** them (except -m and -x).
* Make sure that the supplied wordlist has **5 words or less**

## medusa
* Command used in Lab 4-1: ` medusaa -h [ip address] -u [username] -P [rsmangler output file] -M [module(http or ssh)]`