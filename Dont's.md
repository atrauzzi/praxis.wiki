This is a list of things that you might be inclined to do or make, but are explicitly forbidden as part of the conventions prescribed by this library.

 - Classes with the word `Repository` in their name
   - Make extension methods for `IQueryable` or `IEnumerable`
   - Your `DbContext` _is_ your repository.
 - Classes with the word `Helper` in their name
   - Instead, consider putting the desired functionality inside of your domain models
 - Classes with the word `Mapper` in their name
   - Be vigilant for reasons to avoid creating mapper classes, they can be a sign of troubles in your architecture or integration
   - Your domain objects should be sufficient most of the time
   - Consider creating extension methods or alternate constructors
 - Projections
   - Your domain model should be structured such that the bare minimum amount of data is always retrieved
   - Don't sweat a few additional columns being retrieved - again, your domain model should be modular via `Include`s during query building
 - DTO classes for use between your infrastructure and your domain
   - Instances of your domain objects are sufficient and give your project a consistent data structure to rally around
   - Remember, your domain objects don't always have to be fully hydrated when fetched
 - Exceptions
   - Don't catch exceptions for the sole purpose of logging
   - Don't catch exceptions unless you intend for processing to continue
   - Most of the time, you will not need to catch an exception at the same level as the statement that triggers it
 - Domain models in the DI/IoC container
   - They do not belong there as their lifecycle cannot reliably participate in this system
   - Consider creating infrastructure services or find improvements in how and what values you are passing to your logic layers
 - C# `foreach`
   - Do not use them
   - Instead, use the LINQ `ForEach` - if it's not available, try adding a `ToList` first
 - Templates
   - Only reference JavaScript or CSS from templates referenced by controllers. Or, put differently, don't reference JavaScript or CSS from partials or layouts.
   - Only reference one JavaScript and one CSS file per page.
 - Controllers & Actions
   - Actions must only be responsible for handling one MIME content type
   - Some repetition between actions is forgivable, don't over-apply DRY in controllers
   - Do not directly access `DbContext`s from anywhere inside of controllers
   - Do not create envelope formats for things like status information - instead, make proper use of HTTP status codes
   - Do not use attribute/conventions based routing

Nothing about praxis will prevent you from deviating from this list.  That said, this list is based on real-world experience with web project structure.  It's intended to minimize the amount of code necessary to implement features as well as increase the modularity of and facilitate the refactoring of code.