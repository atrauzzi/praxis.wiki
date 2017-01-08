This is a list of things that you might be inclined to do or make, but are explicitly forbidden in this design.

 - Classes with the word `Repository` in their name
   - Make extension methods for `IQueryable` or `IEnumerable` off of your domain objects
   - Your `DbContext` is your repository.
 - Classes with the word `Helper` in their name
   - Instead, consider putting the desired functionality inside of your domain models
 - Projections
   - Your domain model should be structured such that the bare minimum amount of data is always retrieved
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