# Raptor RichJSON Format
The so called RichJSON Format acts as an extension to the standard JSON Format and brings many new commands and features. But see for yourselfe.

## Struct Inheritance `{}`
```JS
{
     "A": {
          "memberA": "content"
     },
     "B": {
          "memberB": "content"
     },
     "C::A, B": {
          "memberC": "content"
     }
}
```
Note the `::` in the key of `“C::A, B”`, this character is interpreted as an inheritance character, everything after the inheritance character is interpreted as a reference. In this case we have two references `A` and `B`.
**Result:**
```JS
{
     "A": {
          "memberA": "content"
     },
     "B": {
          "memberB": "content"
     },
     "C": {
          "memberA": "content"
          "memberB": "content"
          "memberC": "content"
     }
}
```

## String Commands
``
### #ref