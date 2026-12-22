# 🍊🍏 Functional Discriminated Union

Functional.DiscriminatedUnion is a C# library that provides a lightweight implementation of discriminated unions, also known as tagged unions or sum types.

## Overview

A discriminated union is a type that holds one value out of a fixed set of types. The union knows which type it holds, so you can handle each case in a type-safe way. A method can, for example, return either a created user or an updated user, without exceptions, null or a shared base class.

## Features

- **Lightweight**: a single type, `OneResult`, with no dependencies.
- **Implicit conversions**: return a value directly, without wrapping it yourself.
- **Matching**: `Match` returns a result for each case, and `When` executes an action for each case.
- **Safe access**: `TryGetT1` to `TryGetT4` read the value without throwing.

## Installation 🚀

```shell
dotnet add package Functional.DiscriminatedUnion
```

## Usage 🛠️

```csharp
using Functional.DiscriminatedUnion;
```

`OneResult` supports one to four types:

- `OneResult<T1>`
- `OneResult<T1, T2>`
- `OneResult<T1, T2, T3>`
- `OneResult<T1, T2, T3, T4>`

### Create a union

Values are converted to the union implicitly:

```csharp
public record UserCreated(int Id, string Name);
public record UserUpdated(int Id, string Name, DateTime UpdatedAt);
```

```csharp
OneResult<UserCreated, UserUpdated> CreateOrUpdateUser(bool exists)
{
    if (!exists)
    {
        return new UserCreated(1, "User Name");
    }

    return new UserUpdated(1, "User Name changed", DateTime.UtcNow);
}

var result = CreateOrUpdateUser(exists: false);
```

### `Match`: get a result for each case

```csharp
var output = result.Match(
    created => $"Created: {created.Name}",
    updated => $"Updated: {updated.Name} at {updated.UpdatedAt}");
```

### `When`: execute an action for each case

```csharp
result.When(
    created => Console.WriteLine($"Created: {created.Name}"),
    updated => Console.WriteLine($"Updated: {updated.Name}"));
```

### Read the value directly

```csharp
if (result.TryGetT1(out var userCreated))
{
    Console.WriteLine($"Id: {userCreated.Id}, Name: {userCreated.Name}");
}

if (result.IsT2)
{
    UserUpdated userUpdated = result.AsT2(); // Throws InvalidOperationException if the union holds another type
}
```

> Pass one delegate per type. The shorter overloads are inherited from the smaller unions: `Match` throws an `InvalidOperationException` and `When` does nothing if the value has a type without a delegate.

## Compatibility 🧩

The package targets .NET Standard 2.1, so it works with .NET Core 3.0 and later, including all current .NET versions. It has no runtime dependencies.

## Feedback 💬

The source code is on [GitHub](https://github.com/ricardotondello/Functional.DiscriminatedUnion). Found a bug or have an idea? Please [open an issue](https://github.com/ricardotondello/Functional.DiscriminatedUnion/issues).
