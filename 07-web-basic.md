# 07 - Web Basic
Category: web
Points: 100

I viewed the page source and found a hidden form value named `secret`.
I sent the value to the server using curl and the response contained the flag.
I also tried to inspect with browser devtools to find parameters.

Commands I used:
```bash
# view source
curl -s 'http://example.com/challenge' > page.html
grep -i "hidden" page.html
# send hidden value back (example)
curl -s -X POST -d "secret=VALUE" 'http://example.com/check' 
```

Flag:
`picoCTF{example_flag_web_basic}`
