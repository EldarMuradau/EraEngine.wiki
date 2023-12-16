## Getting started
Era Engine supports .NET 8.0 Native AOT compilation for user scripting libraries.

First of all every user script must be a public class inharited from `Script` class. 

For example:

    using EraScriptingCore.Domain;
    using EraScriptingCore.Core;

    namespace EraScriptingProjectTemplate;

    public class TestScript : Script
    {

        public override void Start()
        {
            Debug.Log("User script");
        }
    }

Working with the script you can override the `Start()` and `Update(float dt)` methods.

## Collision detecting
To detect collision from the script class you should inharit from the `ICollidable` interface and implement next methods:

    void OnCollisionEnter(EEntity collision);
    void OnTriggerEnter(EEntity trigger);

Soon other collision state callbacks will be part on scripting. Now it's only core engine features. 

## Script
Every `Script` class also implements `EComponent` abstract class. That's why you can use `EEntity Entity` field to
get current entity.

`EEntity` objects is a central objects, which owns components and represents a single engine entity on the scene (or prefab).
By default, every `EEntity` has a `TransformComponent` in `Dictionary<string, EComponent> Components`.

After writing a script, you must add it to the script registry, to use it in engine (That's because Native AOT doesn't implement
reflection).

You can do it like that:

    public static class Core
    {
        ...
        internal static Dictionary<string, Func<Script>> Types = new();
        private static void RegisterClasses() 
        {
            ...
            Types.Add("TestScript", () => new TestScript());
            ...
        }
        ...
    }