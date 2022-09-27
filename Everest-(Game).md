# Spoilers Ahead

* Base 11 number system
* Modulus based
 * For any calculation, do it with mod 11 to the end
   * eg. a / b ≡ c means a / b ≡ c mod 11
 
```
a⸽b + c⸽d ≡ a+c⸽b+d`
a⸽b \* c⸽d ≡ (a\*c)-(b\*d)⸽(a\*d)+(b\*c)
```
### Division
```
a⸽b / c⸽d ≡ e⸽f
c⸽d * e⸽f = a⸽b
c⸽d * e⸽f = (c\*e)-(d\*f)⸽(c\*f)+(d\*e)
      a⸽b = (c\*e)-(d\*f)⸽(c\*f)+(d\*e)
```
```
a⸽b / c⸽d ≡ e⸽f
