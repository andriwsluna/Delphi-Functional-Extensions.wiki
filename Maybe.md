## Whats is Maybe?
Maybe is a monad to help you to use the context box. Exposing the null pointer. 
### Why?
In this code
``` delphi
Function GetPerson() : TPerson;
```
What is the guarantee that you will actually receive a person from `GetPerson()` function?

Given the fact that Delphi is not Null Safety, so there is no guarantee that a person will actually be returned from the function.

### How to solve this, as usually?
``` delphi
procedure TForm1.Button1Click(Sender: TObject);
var
  Person : TPerson;
begin
  Person := GetPerson();

  if Assigned(Person) then
  begin
    ShowMessage(Person.ToString())
  end;
end;
```
### How the Maybe monad can help you with this?

Imagine that the function's return is a person box. This box may (or may not) contain a person.

Now we have this code:
``` delphi
Function GetPerson() : Maybe<TPerson>;
```
### How to manipulate the result now?
The Maybe monad has a method called `OnSome(Callback)`. The Callback parameter is a refence to a procedure thas receive a person as argument.

We can then use anonymous procedures:
``` delphi
procedure TForm1.Button1Click(Sender: TObject);
begin
  GetPerson().OnSome
  (
    procedure(Person : TPerson)
    begin
      ShowMessage(Person.ToString())
    end
  );
end;
```
Let's face it, anonymous functions have an ugly syntax in Delphi.Fortunately we can use declared functions/procedures:
``` delphi
procedure ShowPerson(Person : TPerson);
begin
  ShowMessage(Person.ToString());
end;

procedure TForm1.Button1Click(Sender: TObject);
begin
  GetPerson().OnSome(ShowPerson);
end;
```
Note that when using Maybe, we are induced to break our code into small functions. And these small functions have a single responsibility. That is making the code more concise and more reusable.

In this context, the method `ShowPerson()` will only be called if exists a person in the result of `GetPerson()`. 

### See a full example [here](https://github.com/andriwsluna/Delphi-Functional-Extensions/blob/main/examples/basic/maybe/uMainForm.pas).

