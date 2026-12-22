# Compass 🧭

```python
class Compass:
    """Computational Biology & Pharmaceutical AI Study @ CAU Pharmacy"""
    members = ["bio", "pharma", "AI"]

    def christmas_tree(self, height=7):
        print(" " * (height - 1) + "★")
        for i in range(height):
            print(" " * (height - 1 - i) + "*" * (2 * i + 1))
        print(" " * (height - 2) + "|||")

    def wish(self):
        return "Merry Christmas! 🎅"


if __name__ == "__main__":
    c = Compass()
    c.christmas_tree()
    print(c.wish())
```

```
$ python tree.py
      ★
      *
     ***
    *****
   *******
  *********
 ***********
*************
     |||
Merry Christmas! 🎅
```
