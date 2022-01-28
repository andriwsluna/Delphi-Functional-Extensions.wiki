# What's TResult ?
Is a Enum with two possibles options: Positve result and Negative result.

## How to define the results?
`TResult< Ok, Err>` is a generic class type. Set your `Success` type in `Ok` place. And your `Fail` type in `Err` place.

Like the following:
``` delphi
TResult<integer, string>;
```
## Why?
How the resturn type of the following function?
``` delphi
Function OpenSQL(SQL : String) : ???
```
Usually is a boolean:
``` delphi
Function OpenSQL(SQL : String) : Boolean;
```
Where return `True` when works and `False` on error.

### But if a error occurs, what's it that error?
Usually is a Exception. In this case, this exception must be handled.

### If you want to pass a message to who calls this function, how to do this?
Usually, it's work:
``` delphi
Function OpenSQL(SQL : String ; Var Error : string) : Boolean;
```
If a error occurs, the `Error` variable is assigned with the error message.

But this is a bad praticle. Cause `Side Effect` and turn our function to a impure function.
## How to solve this with TResult?
Define the positive and negative result. And then, declare the function like the following:
``` delphi
Function OpenSQL(Const SQL : string) : TResult<TDataset, string>;
```
And then use implict type cast to assign the result:
``` delphi
function TForm1.OpenSQL(SQL: String): TResult<TDataset, string>;
begin
  if LowerCase(SQL) = 'select * from master' then
  begin
    Result := TMyDataset.Create(nil);
  end
  else
  begin
    result := 'Syntax error.';
  end;
end;
```

  



