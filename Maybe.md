## Whats is Maybe?
In this code
``` delphi
Function GetPerson() : TPerson;
```
What is the guarantee that you will actually receive a person from `GetPerson()` function?

Given the fact that Delphi is not Null Safety, so there is no guarantee that a person will actually be returned from the function.

### How to solve this, as usually?
``` delphi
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


