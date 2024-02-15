## Game Objects in Era Engine
Game Objects in Era Engine is a basic game entity used by the game engine.
`EEntity` is a base class for all game objects in Era Engine. 

## `EEntity` public fields

- `List<EEntity> Childs` is a list of childs. Represents a part of object graph
- `ComponentsContainer Components` is a collection of components of type `EComponent`
- `EEntity? Parent` is a reference to parent object.

## `EEntity` public properties

- `int Id { get; init; }` is an object Id
- `EEntityFilter Filter { get; init; }` is an object filter mask
- `string Name { get; init; }` is an object name
- `bool IsInitialized { get; private set; }` is a property to mark an object as inited
- `bool ActiveSelf { get; set; }` is used to set object visibility.

## `EEntity` public constructors

- `EEntity()` is a default constructor
- `EEntity(string name, EEntityFilter filter)` used to set object's name and filter mask
- `EEntity(int id, string name, EEntityFilter filter = default)` used to set up object's id, name and filter mask (optional).

## `EEntity` public methods

- `T? GetComponent<T>() where T : EComponent, new()` is used to get component from entity by it's type
- `T CreateComponent<T>(params object[] args) where T : EComponent, new()` is used to create component and call it's virtual `InitializeComponentInternal(...)` method (only for basic components like `RigidbodyComponent` etc.)
- `void RemoveComponent<T>(bool sync = false) where T : EComponent, new()` used to remove a component. Trigger `bool sync` is used to sync it with the game engine. Don't set it to `true` for you custom components
- `static EEntity Instantiate(EEntity original, Vector3 position, Quaternion rotation, EEntity? parent = null)` used to instantiate a game ebject using it's template
- `static EEntity Instantiate(EEntity original, EEntity? parent = null)` used to instantiate a game ebject using it's template
- `EComponent CopyComponent(EComponent component)` used to copy a component by it's reference
- `void RemoveChild(EEntity entity)` used to remove a child object from `Childs`
- `void Release()` used to release a game object manualy.

## Pipeline

- `void Start()` called at the beginning of the scene simulation. Calls `void Start()` from every alive component from the `ComponentsContainer field`
- `void Update(float dt)` called every frame by the game engine. Calls `void Update(float dt)` from every alive component from the `ComponentsContainer field`.

## EEntityFilter

`struct EEntityFilter(int Id)` is a record struct used to represent an entity's filter mask. If it's set to `-1`, game object will be released by the game engine on the next scripting reload.

## Derrived types

If you want to customize you entity object you can derrive you class from `EEntity` and then override some logic.