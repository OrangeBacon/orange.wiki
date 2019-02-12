```
let x: String = "Hello";
let y: *String = &x;
let z: String = *y;

let s: [5: UInt16] = [1,2,3,4,5];
```

```
using std::console;
using std::env;

fn main(): i16 {
    let myVar: string = $"Hello, {args[1]}!";
    println(myVar);
    return 0;
}
```