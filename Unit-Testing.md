Not only do developers write their code, but they also ensure that there is a minimum amount of bugs in the system. They do so by writing tests. Tests do not ensure that there won’t be bugs of any kind. Properly written tests (tests that take edge cases into account) only try to minimize the number of bugs. In simple words, a test is nothing more than a method that checks whether or not the code returns the expected output. In more technical words this means that we isolate a section of code to verify its correctness. Decoupled code goes hand in hand with testing. Therefore, writing to interfaces will become a requirement in our project. An example is given below.
```
public class Account
{

}
```
Instead of creating an Account as shown above, we create an interface called IAccount and implement it. Interfaces can be automatically generated after you have written your class, so do not worry too much about it when writing your classes.
```
public class Account : IAccount
{

}
```
However, when creating an instance of a class, you should write to interfaces. This means that instead we will be writing ```IAccount account = new Account();``` rather than ```Account account = new Account();``` We do not use the keyword var in this case either. Let’s say we create a new class because apparently there is a different kind of account, let’s say DifferentAccount. We now only have to:
1. Write the class
2. Change the  second part of the assignment. ```IAccount account = new DifferentAccount();``` The rest of the code will stay the same because using IAccount dictates you to be limited to what IAccount contains (the methods).

Related Materials:
* [Unit Testing Tutorial for C# Developers](https://www.youtube.com/watch?v=HYrXogLj7vg) (45 Minute Video)
* [Interfaces in C#](https://www.youtube.com/watch?v=A7qwuFnyIpM&t=455s) (48 Minute Video)