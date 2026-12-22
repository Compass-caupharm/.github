# Compass 🧭

```python
class Compass:
    """Computational Biology & Pharmaceutical AI Study @ CAU Pharmacy"""
    members = ["biology", "pharmacy", "AI"]

    def christmas_tree(self, tiers=(4, 5, 6)):
        n = 2 * (len(tiers) - 1) + tiers[-1]
        print(" " * (n - 1) + "★")
        for t, rows in enumerate(tiers):
            for i in range(rows):
                k = 2 * t + i
                print(" " * (n - 1 - k) + "*" * (2 * k + 1))
        for _ in range(2):
            print(" " * (n - 2) + "|||")

    def wish(self):
        return "Merry Christmas! 🎅"


if __name__ == "__main__":
    c = Compass()
    c.christmas_tree()
    print(c.wish())
```

```ansi
$ python tree.py
         [33;1m★[0m
         [32m*[0m
        [32m*[0m[32m*[0m[32m*[0m
       [32m*[0m[31;1mo[0m[32m*[0m[32m*[0m[32m*[0m
      [32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m
       [32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m
      [32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[33;1mo[0m[32m*[0m
     [32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m
    [32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m
   [32m*[0m[32m*[0m[32m*[0m[36;1mo[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m
     [32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m
    [32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m
   [32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[35;1mo[0m[32m*[0m[32m*[0m[32m*[0m
  [32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m
 [32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m
[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[31;1mo[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m[32m*[0m
        [33m|||[0m
        [33m|||[0m
[31;1mMerry Christmas! 🎅[0m
```
