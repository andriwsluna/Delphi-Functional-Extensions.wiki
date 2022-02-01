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
### How to solve this with TResult?
Define the positive and negative result. And then, declare the function like the following:
``` delphi
Function OpenSQL(Const SQL : string) : TResult<TDataset, string>;
```
And now, the function returns a box with a `TDataset` or a `string`, but not both.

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
## How to manipulate TResult?
### OnSuccess
`OnSucces(CallBack)` is a method thats receive a procedure as CallBack argument. This procedure must have a argument of Success type. In our example, the Success Type is `TDataset`.

Using anonymous procedure, to handle a success event, we have this code:
``` delphi
begin
  OpenSQL('select * from master')
    .OnSuccess
    (
      procedure(dataset : Tdataset)
      begin
        if dataset.IsEmpty then
        begin
          ShowMessage('Dataset is empty');
        end;
      end
    )
end;
```
### OnFail
`OnFail(CallBack)` is a method thats receive a procedure as CallBack argument. This procedure must have a argument of Failtype. In our example, the FailType is a string.


Using anonymous procedure, to handle a `Fail Event`, we have this code:
``` delphi
begin
  OpenSQL('select * from person')
    .OnFail
    (
      procedure(ErrorMessage : string)
      begin
        ShowMessage(ErrorMessage);
      end
    )
end;
```
### Currying OnSuccess and OnFail
To handle the two events, do this:
``` delphi
begin
  OpenSQL('select * from person')
    .OnSuccess
    (
      procedure(dataset : Tdataset)
      begin
        if dataset.IsEmpty then
        begin
          ShowMessage('Dataset is empty');
        end;
      end
    )
    .OnFail
    (
      procedure(ErrorMessage : string)
      begin
        ShowMessage(ErrorMessage);
      end
    )
end;
```
### How to simplify this code?
Turn the Callbacks in declared procedures like following:
``` delphi
procedure TForm1.VerifyDataset(Dataset: TDataset);
begin
  if Dataset.IsEmpty then
  begin
    ShowMessage('Dataset is empty');
  end;
end;

procedure TForm1.ShowErrorMessage(ErrorMessage: String);
begin
  ShowMessage(ErrorMessage);
end; 
```
And then, do this:
``` delphi
begin
  OpenSQL('select * from person')
    .OnSuccess(VerifyDataset)
    .OnFail(ShowErrorMessage)
end;
``` 
## See the full example [here](https://github.com/andriwsluna/Delphi-Functional-Extensions/tree/main/examples/basic/result)



