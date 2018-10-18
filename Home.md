For help run:

`python scrunch.py -h`

`usage: scrunch.py [-h] [-f file] [-u] [-l] [-d] [-hex] [-ex exclude]`
                  `[--no-digit-start] [--no-rep]`
                  `MIN MAX charset`

`positional arguments:`
  `MIN               Min length of combination`
  `MAX               Max length of combination`
  `charset`

`optional arguments:`
  `-h, --help        show this help message and exit`
  `-f file           output text file name. Prints to STDOUT by default`
  `-u                Use all uppercase characters. Overrides charset`
  `-l                Use all lowercase characters. Overrides charset`
  `-d                Use all decimal numbers. Overrides charset`
  `-hex              Use all hex numbers. Overrides charset`
  `-ex exclude       Exclude char sequence`
  `--no-digit-start  Do not start with digit`
  `--no-rep          Any symbol can occur only once.`

`Example 1: `
 `python3 word.py --no-rep -ex ABC 3 5 ABCDEFGH123456`
`Example 2:`
 `python3 word.py --no-rep -f wordlist.txt -u -l -d 6 6 DUMMYCHARSET`