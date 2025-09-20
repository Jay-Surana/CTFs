# 04 - First Grep
Category: forensics
Points: 100

I downloaded the large text file. I searched for `picoCTF` using grep.
The line containing the flag was returned and I copied it.

Commands I used:
```bash
grep -i "picoCTF" file.txt
# if file is binary
strings file.bin | grep -i picoCTF
```

Flag:
`picoCTF{example_flag_first_grep}`
