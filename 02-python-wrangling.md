# 02 - Python Wrangling
Category: general
Points: 10

I downloaded `ende.py`, `pw.txt`, and `flag.txt.en`.
I read `pw.txt` to get the password. Then I ran the decrypt script.
The script asked for the password, I entered it, and it printed the flag.

Commands I used:
```bash
ls -l
cat pw.txt
python3 ende.py -d flag.txt.en
```

If script is not executable, run:
```bash
chmod +x ende.py
./ende.py -d flag.txt.en
```

Flag:
`picoCTF{example_flag_python_wrangling}`
