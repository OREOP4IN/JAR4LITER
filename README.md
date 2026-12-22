# Jar puzzle: measure 4 litres

A text game based on the classic water-jar puzzle. You have a 3-litre jar and a 5-litre jar. Fill, empty and pour until jar B holds exactly 4 litres.

I wrote it in January 2022 as a programming exercise at Institut Teknologi Bandung.

## Run it

The Python version is the finished one:

```bash
python Jar4Liter.py
```

## C version

`Jar4Liter/main.c` is an unfinished port. It compiles, but its `switch` has no `break` statements, so every move ends with jar B at 4 litres and the game never stops.

```bash
gcc Jar4Liter/main.c -o jar4liter
```
