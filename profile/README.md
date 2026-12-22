# Compass 🧭

```python
class Compass:
    """Computational Biology & Pharmaceutical AI Study @ CAU Pharmacy"""
    members = ["biology", "pharmacy", "AI"]

    def christmas_tree(self, height=12):
        print(" " * (height - 1) + "★")
        for i in range(height):
            print(" " * (height - 1 - i) + "*" * (2 * i + 1))
        for _ in range(2):
            print(" " * (height - 2) + "|||")

    def wish(self):
        return "Merry Christmas! 🎅"


if __name__ == "__main__":
    c = Compass()
    c.christmas_tree()
    print(c.wish())
```

<table align="center"><tr><td>

```ansi
$ python tree.py
           [33;1m★[0m
           [32m*[0m
          [32m*[0m[32m*[0m[32m*[0m
         [32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m
        [32m*[0m[32m*[0m[31;1mo[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m
       [32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m
      [32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[33;1mo[0m[32m*[0m[32m*[0m[32m*[0m
     [32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m
    [32m*[0m[32m*[0m[32m*[0m[32m*[0m[36;1mo[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m
   [32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m
  [32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[35;1mo[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m
 [32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m
[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[31;1mo[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m
          [33m|||[0m
          [33m|||[0m
[31;1mMerry Christmas! 🎅[0m
```

</td></tr></table>
