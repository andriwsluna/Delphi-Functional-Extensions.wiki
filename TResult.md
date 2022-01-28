# What's TResult ?
Is a Enum with two possibles options: Positve result and Negative result.

## How to define the results?
`TResult< Ok, Err>` is a generic class type. Set your `Success` type in `Ok` place. And your `Fail` type in `Err` place.

Like the following:
```` pascal
TResult<TDataset, string>;
````


