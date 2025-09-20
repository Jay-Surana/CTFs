# 03 - Warmed Up
Category: crypto
Points: 50

The challenge gave a hex value. I removed the `0x` and converted hex to decimal or text.
I tried both conversions until the output looked like a flag.

Commands I used:
```bash
# hex to decimal
python3 -c "print(int('3D',16))"
# hex to ascii
python3 -c "print(bytes.fromhex('68656c6c6f').decode())"
```

Flag (example):
`picoCTF{example_flag_warmed_up}`
