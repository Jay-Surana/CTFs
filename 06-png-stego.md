# 06 - PNG Stego
Category: forensics
Points: 150

I downloaded an image and opened it with a hex viewer and `strings` to look for hidden text.
I also checked the PNG chunks using `binwalk` or `exiftool` when available.
The flag was in a text chunk or in appended data after the image bytes.

Commands I used:
```bash
file image.png
strings image.png | grep -i picoCTF
binwalk image.png
exiftool image.png
```

If `strings` shows the flag, copy it. If data is appended, use `dd` to extract and inspect.

Flag:
`picoCTF{example_flag_png_stego}`
