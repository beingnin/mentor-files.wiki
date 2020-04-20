Restrict an object from initialization other than one time
------

[Problem?](#)

Corleone family is an infamous crime syndicate. There are many gangsters under this hood who do dirty businesses around the globe. One of the gangsters, Vito Andolini is the Boss of them. But Andolini is very keen in preventing any other from his gang to become the next boss. In other words, all members in this gang are gangsters but only one Boss who is also a gangster.

**Heads Up** : There are two types of data entities in the aforementioned problem. One is `Boss` and the other is `Member`. They both inherit from `Gangster` type. But the condition is you have to prevent creating object of `Boss` more than one time. However object of `Member` can be created as much you want.

Implement the above scenario in the most object oriented way and proper data structures.

[Solutions](#)

The natural fit for this problem is implementing a singleton design pattern. Singleton design pattern is a creation pattern, which ensures that only one object of its kind exists and provides a single point of access to it for any other code. In the above case, we need to create the Boss object (_Vito Andolini_) only for a single time and further call for Boss always should end up in _Vito Andolini_ only. Singleton pattern exactly does this

**1. *Singleton (Unsafe)***

> Create an interface for gangster. This will ensure that all members and the boss has certain things in common

```c#
public interface IGangster
{
	string Name	{ get; }
	int Age { get; }
}
```
> Implement a member. Since the members of gang is infinite, there is no need for special mechanism to be implemented in the member object. It will be a straight forward class which implements `IGangster`

```c#
public class Member:IGangster
{
	private readonly string _name;
	private readonly int _age;
        public Member(string name,int age)
	{
		_name=name;
		_age=age;
	}

 	public string Name { get { return _name; } }
	public int Age { get { return _age; } }
}
```
> But for the type of boss, we need to restrict the code from creating more than one object. Here we implement the singleton pattern

```c#
public sealed class Boss:IGangster
{

	private readonly string _name ;
	private readonly int _age ;
	private static Boss _instance = null;
	public static Boss GetInstance(string name, int age)
	{
		if(_instance == null)
			_instance=new Boss(name, age);
		
		return _instance;
	}
	private Boss(string name,int age)
	{
		_name=name;
		_age=age;
	}

 	public string Name { get { return _name; } }
	public int Age { get { return _age; } }
}
```
For implementing a singleton pattern, we first remove all the public constructors of the type. This will prevent object creation of boss from the outside. But still we need to create boss somehow right? So we add a private constructor for the boss. In addition, setters of the properties of boss are removed and made a mechanism to set it only via constructor. We have placed a private static variable called `_instance` to hold the object if once created. As the last nail on the coffin, we declare the class as `sealed` in an effort to avoid inheritance which potentially could leads to the breaking of singleton


> **What is happening?**


In the above implementation we cannot create an object of boss using `new` keyword since there is no public constructor available. The next option to create a boss is by using the `GetInstance` method which expects the name and age of the boss. For the first time `GetInstance` is called, it will check whether the `_instance` is null or not. Since it is the first time it will be null and a new object of Boss will be created(_using the private constructor_) with the given name and age and will be saved to `_instance` and returned. For the subsequent call to `GetInstance`, no object will be created but the object stored in the `_instance` will be returned. In other words, the object of boss can be created only once.

[Test cases](#)

```C#
	var member1 = new Member("alex", 30);		
	Console.WriteLine("Member named "+member1.Name+" created");//Member named alex created
		
	var member2 = new Member("john", 27);
	Console.WriteLine("Member named "+member2.Name+" created");//Member named john created		
		
	var boss1= Boss.CreateBoss("Vito Andolini",63);
	Console.WriteLine("Boss name : "+boss1.Name); //Boss name: Vito Andolini
		
	var boss2= Boss.CreateBoss("Sasi Tharoor",55);
	Console.WriteLine("Boss name : "+boss2.Name); //Boss name: Vito Andolini
		
	var boss3= Boss.CreateBoss("Pinarayi Vijayan",60);
	Console.WriteLine("Boss name : "+boss3.Name); //Boss name: Vito Andolini
```

**Note:** This code doesn't account to thread safety at all. For thread safety, you need to implement lock mechanism in addition to the above

[References](#)

* [https://refactoring.guru/design-patterns/singleton](https://refactoring.guru/design-patterns/singleton)