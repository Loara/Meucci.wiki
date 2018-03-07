We've seen in previous chapters primitive types, saying they are defined by compiler. **Reference type** contrary to them are created by programmers inside modules and can be exported whit them.

Contrary to primitive type variables, when it's declared a reference type variable compiler doesn't allocated memory for the object, but for a *pointer pointing that object data*. Furthermore reference objects (data contained in a reference type variable) can contain inside other variables called **fields**.

Suppose we want to create a Point type, an object representing a classic point on plane. It's characterized by x-coordinate and y-coordinate (supposing both are integer numbers). So our Point type declaration (a type has to be declared before using it) will be:

```
type Point{
 real x;
 real y;
}
```

We've used `type` keyword to declare it, followed by name and by fields each of them must be finished by `;` .

To each field can be associated one or more modifiers, that are divided in:

 * **memorization** modifiers say how field must be stored in memory. Current memorization modifiers are `ghost`, `gpacked` and `override`;

 * **access** modifiers delimit data accesses. Current access modifiers are `read` and `shadow`

Every field can have at most one memorization modifier and at most one access modifier, then memorization modifier must precede access modifier if exists.

In next sections it will talk about these modifiers.