Welcome to the ReflectionWithCustomAttribute wiki!

I have a general distaste for decorating my code with Attributes and Annotations.

A C# program has certain attributes which influence the behavior. An attribute is a declarative tag used to convey information to the runtime about the behavior of the elements such as classes, enumerators and assemblies.

They are used for adding metadata, such as compiler instructions and other information as comments, descriptions, methods and classes to the program.

The .NET framework contains a number of predefined attributes. The code to test the predefined attributes and act upon the values they contain is also added as a part of the runtime and the Software Development Kit (SDK).
> public class SowftwareEngenear : Attribute
>     {
>         public string Name { get; set; }
>         public int Age { get; set; }
>         public string Language { get; set; }
>         public SowftwareEngenear(string name, int age, string language)
>         {
>             Name = name;
>             Age = age;
>             Language = language;
>         }
>     }


In C#, reflection is used to reflect all the information about a program. The programs make use of the reflection to get the class information at the runtime. They can also reflect the information about a program.

Reflection is used in the process of obtaining type information at runtime. The classes that provide the information of a running program are in the System.Reflection namespace.

The namespace contains classes that allow the programmers to obtain information about the application that is executing and add types, values and objects dynamically to that application.

The term reflection is used for the following purposes:

1) Viewing metadata: Allows the user to view the attribute information from the code at runtime.

2) Performing type discovery: It allows the user to examine the various types in an assembly and instantiate them.

3) Late binding to the methods and properties: It allows the user to call properties and methods on dynamically instantiated objects using the type discovery.

4) Reflection emit: It allows the user to create new types at runtime and use them to perform the tasks.

Getting all types (classes) which has SowftwareEngenear custom attribute:
_            var projectTypes = Assembly.GetExecutingAssembly().GetTypes()._
                _Where(w => baseProjectType.IsAssignableFrom(w) && _
                _w.IsHasCustomAttribute<SowftwareEngenear>()).ToList();_

after this we can create inctances (objects) of those types by using Activator:

Starting all projects:
            `projectTypes.ForEach(f =>`
            `{`
                `var project = Activator.CreateInstance(f) as IProject;`
                `project.Run();`
            `});`