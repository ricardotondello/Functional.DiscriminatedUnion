# 🍊🍏 Functional Discriminated Union

[![Build](https://github.com/ricardotondello/Functional.DiscriminatedUnion/actions/workflows/dotnet.yml/badge.svg?branch=main)](https://github.com/ricardotondello/Functional.DiscriminatedUnion/actions/workflows/dotnet.yml)
[![Quality Gate](https://sonarcloud.io/api/project_badges/measure?project=ricardotondello_Functional.DiscriminatedUnion&metric=alert_status)](https://sonarcloud.io/dashboard?id=ricardotondello_Functional.DiscriminatedUnion)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=ricardotondello_Functional.DiscriminatedUnion&metric=coverage)](https://sonarcloud.io/component_measures?id=ricardotondello_Functional.DiscriminatedUnion&metric=coverage)
[![NuGet latest version](https://badgen.net/nuget/v/Functional.DiscriminatedUnion/latest)](https://nuget.org/packages/Functional.DiscriminatedUnion)
[![NuGet downloads](https://img.shields.io/nuget/dt/Functional.DiscriminatedUnion)](https://www.nuget.org/packages/Functional.DiscriminatedUnion)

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

## Contributing 👥

Contributions are welcome! If you find a bug or have a feature request, please open an issue on GitHub.
If you would like to contribute code, please fork the repository and submit a pull request.

## License 📄

This project is licensed under the MIT License.
See [LICENSE](https://github.com/ricardotondello/Functional.DiscriminatedUnion/blob/main/LICENSE) for more information.

## Support ☕

<a href="https://www.buymeacoffee.com/ricardotondello" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" style="height: 60px !important;width: 217px !important;" ></a>
