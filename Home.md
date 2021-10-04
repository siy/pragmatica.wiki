# Introduction To Pragmatic Functional Java

The Pragmatic Functional Java (PFJ) is an attempt to define new idiomatic Java coding style.
Coding style, which will completely utilise all features of current and upcoming Java versions.
Coding style, which will involve compiler to help writing concise yet reliable and readable code.

While this style can be used even with Java 8, with Java 11 it looks much cleaner and concise.
It gets even more expressive with Java 17 and benefits from every new Java language feature.

But PFJ is not a free lunch, it requires significant changes in developers' habits and approaches.
Changing habits is not easy, traditional imperative ones are especially hard to change. 

Is it worth it? Definitely! PFJ code is concise, expressive and reliable, easy to read and maintain. In most cases 
if code compiles - it works, because PFJ style allows eliminating whole classes of errors like NPE or unhandled exceptions.

## Elements Of Pragmatic Functional Java

PFJ is derived from wonderful [Effective Java](https://www.amazon.com/dp/0134685997/) book with
some additional concepts and conventions, in particular derived from Functional Programming.

Note that despite use of FP concepts, PFJ does not try to enforce FP-specific terminology. (Although references are
provided for those who is interested to explore those concepts further).

All PFJ elements are focused on:
- reducing mental overhead
- improving code reliability
- improving long term maintainability
- involving compiler to help write correct code
- making writing correct code easy and natural; writing incorrect code, while still possible, should require efforts

There is only two key PFJ elements:

- Avoid `null` as much as possible
- No business exceptions

Below each key element is explored in more details:

### Avoid `null` As Much As Possible (ANAMAP rule)
Nullability of variables is one of the [Special States](https://dev.to/siy/leveraging-java-type-system-to-represent-special-states-688).
They are a well known source of run-time errors and boilerplate code. To eliminate these issues and represent values
which can be missing, PFJ uses [Option<T>](https://github.com/siy/pragmatica/blob/main/core/src/main/java/org/pfj/lang/Option.java) container.
This covers all cases when such a value may appear - return values, input parameters or fields.

In some cases, for example for performance or compatibility with existing frameworks reasons, use of classes may use
`null` internally. These cases must be clearly documented and invisible to class users, i.e., all class API's should use `Option<T>`.

This approach has several advantages:
- Nullable variables are immediately visible in code. No need to read documentation/check source code/rely on annotations.
- Compiler distinguishes nullable and non-nullable variables and prevents incorrect assignments between them.
- Remove all boilerplate necessary for `null` checks

### No Business Exceptions (NBE rule)
PFJ uses exceptions only to represent cases of fatal, unrecoverable failures. Such an exceptions might be intercepted
only for purposes of logging and graceful shutdown of the application. All other exceptions and their interception
are discouraged and avoided as much as possible.

Business exceptions are another case of [Special States](https://dev.to/siy/leveraging-java-type-system-to-represent-special-states-688).
For propagation and handling of business level errors PFJ uses [Result<T>](https://github.com/siy/pragmatica/blob/main/core/src/main/java/org/pfj/lang/Result.java) container.
Again, this covers all cases when error may appear - return values, input parameters or fields. Practice shows that fields rarely (if ever)
need to use this container.

There are no justified cases when business level exceptions can be used. Interfacing with existing Java libraries and legacy code performed via
dedicated wrapping methods. The [Result<T>](https://github.com/siy/pragmatica/blob/main/core/src/main/java/org/pfj/lang/Result.java) container
contains implementation of these wrapping methods.

The `No Business Exceptions` rule provides following advantages:
- Methods which can return error are immediately visible in code. No need to read documentation/check source code/analyze call tree to
  check which exceptions can be thrown and under which conditions.
- Compiler enforces proper error handling and propagation
- Virtually zero boilerplate for error handling and propagation
- Code can be written for `happy day scenario` and errors handled at the point where this is most convenient - original intent of exceptions, which was never actually achieved
- Code remains composable, easy to read and reason about, no hidden breaks or unexpected transitions in the execution flow - `what you read is exactly how your code will be executed`

## Transforming Legacy Code Into PFJ Code

OK, key elements seems looking good and useful, but how real code will look like?

Let's start from quite typical backend code:

<div style="background-color: rgb(50, 50, 50);">

```java
public interface UserRepository {
    ...
    User findById(User.Id userId)
    ...
}

...

public interface UserProfileRepository {
    ...
    UserProfile findById(User.Id userId);
    ...
}

...

public class UserService {
    private final UserRepository userRepository;
    private final UserProfileRepository userProfileRepository;
    
    ...
    
    public UserWithProfile getUserWithProfile(User.Id userId) {
        User user = userRepository.findById(userId);
    
        if (user == null) {
            throw UserNotFoundException("User with ID " + userId + " not found");
        }
    
        UserProfile details = userProfileRepository.findById(userId);
    
        return UserWithProfile.of(user, details == null 
            ? UserProfile.defaultDetails()
            : details);
    }
}
```
</div>

Interfaces at the beginning of the example are necessary to clarify context.
Main point of interest is the `getUserWithProfile` method. Let's analyze it step by step.
- First statement retrieves the `user` variable from the user repository.
- Since user may not be present in the repository, `user` variable might be `null`. The following `null` check
  verifies if this is the case and throws a business exception if yes.
- Next step is the retrieval of the user profile details. Lack of details is not considered an error. Instead,
  when details are missing, then defaults are used for the profile.

The code above has several issues in it. First and foremost, returning `null` in case if value is not present in repository
is not obvious from the interface. We need to check documentation, look into implementation or make a guess how these repositories work.
Sometimes annotations are used to provide a hint, but this is still does not guarantee API behavior.

In order to fix this issue, let's apply [_ANAMAP_](#avoid-null-as-much-as-possible-anamap-rule) rule to the repositories:
<div style="background-color: rgb(50, 50, 50);">

```java
public interface UserRepository {
    ...
    Option<User> findById(User.Id userId)
    ...
}

...

public interface UserProfileRepository {
    ...
    Option<UserProfile> findById(User.Id userId);
    ...
}
```

</div>
Now there is no need to make any guesses - API explicitly tells that returned value may not be present.

Now let's take a look into `getUserWithProfile` method again. Second thing to note is that method may return value or
may throw an exception. This is a business exception, so we can apply [_NBE_](#no-business-exceptions-nbe-rule) rule.
Main goal of the change - make the fact that method may return value OR error explicit:

<div style="background-color: rgb(50, 50, 50);">

```java
    public Result<UserWithProfile> getUserWithProfile(User.Id userId) {
```
</div>

OK, now we have API's cleaned up and can start changing the code. Fist change will be caused by fact, that `userRepository` now
returns `Option<User>`:

<div style="background-color: rgb(50, 50, 50);">

```java
    public Result<UserWithProfile> getUserWithProfile(User.Id userId) {
        Option<User> user = userRepository.findById(userId);
    }
```

</div>

Now we need to check if the user is present and if not, return an error. With traditional imperative approach code should be looking
like this:

<div style="background-color: rgb(50, 50, 50);">

```java
    public Result<UserWithProfile> getUserWithProfile(User.Id userId) {
        Option<User> user = userRepository.findById(userId);
        
        if (user.isEmpty()) {
            return Result.failure(Causes.cause("User with ID " + userId + " not found"));
        }
    }
```

</dib.

The code does not look very appealing, but it is not worse than original either, so let's keep it for now as is.

Next step is to try to convert remaining parts of code:

<div style="background-color: rgb(50, 50, 50);">

```java
    public Result<UserWithProfile> getUserWithProfile(User.Id userId) {
        Option<User> user = userRepository.findById(userId);
        
        if (user.isEmpty()) {
            return Result.failure(Causes.cause("User with ID " + userId + " not found"));
        }

        Option<UserProfile> details = userProfileRepository.findById(userId);
        
    }
```

</div>

Here comes the catch: details and user are stored inside `Option<T>` containers, so in order to assemble `UserWithProfile` we
need to somehow extract values. Here could be different approaches, for example use `Option.fold()` method.
Resulting code will definitely not be pretty and, most likely will violate [_ANAMAP_](#avoid-null-as-much-as-possible-anamap-rule) rule.

There is another approach - use the fact that `Option<T>` is a container with special properties (FP uses term [Monad](https://dev.to/siy/beautiful-world-of-mondas-2cd6) for them).
In particular, it is possible to transform value inside `Option<T>` using `Option.map()` and `Option.flatMap()` methods.
Also, we know, that `details` value will be either, provided by repository or replaced with default. For this we can use
`Option.or()` method and extract details from container.
Let's try these approaches:

<div style="background-color: rgb(50, 50, 50);">

```java
    public Result<UserWithProfile> getUserWithProfile(User.Id userId) {
        Option<User> user = userRepository.findById(userId);
        
        if (user.isEmpty()) {
            return Result.failure(Causes.cause("User with ID " + userId + " not found"));
        }

        UserProfile details = userProfileRepository.findById(userId).or(UserProfile.defaultDetails());
        
        Option<UserWithProfile> userWithProfile =  user.map(userValue -> UserWithProfile.of(userValue, details));
        
    }
```

</div>

Now we need to write a final step - transform `userWithProfile` container from `Option<T>` to `Result<T>`:

<div style="background-color: rgb(50, 50, 50);">

```java
    public Result<UserWithProfile> getUserWithProfile(User.Id userId) {
        Option<User> user = userRepository.findById(userId);
        
        if (user.isEmpty()) {
            return Result.failure(Causes.cause("User with ID " + userId + " not found"));
        }

        UserProfile details = userProfileRepository.findById(userId).or(UserProfile.defaultDetails());

        Option<UserWithProfile> userWithProfile =  user.map(userValue -> UserWithProfile.of(userValue, details));

        return userWithProfile.toResult(Cause.cause(""));
    }
```

</div>

Let's keep error cause in `return` statement empty for a moment and look again at the code.
We can easily spot an issue: we definitely know, that `userWithProfile` is always present - case,
when `user` is not present is already handled above. How we can fix this?

Note, that we can invoke `user.map()` without checking if user is present or not. The transformation will be applied only
if `user` is present and ignored if not. This way, we can eliminate `if(user.isEmpty())` check. Let's move retrieving
`details` and transformation of `User` into `UserWithProfile` inside the lambda passed to `user.map()`:

<div style="background-color: rgb(50, 50, 50);">

```java
    public Result<UserWithProfile> getUserWithProfile(User.Id userId) {
        Option<UserWithProfile> userWithProfile = userRepository.findById(userId).map(userValue -> {
            UserProfile details = userProfileRepository.findById(userId).or(UserProfile.defaultDetails());
            return UserWithProfile.of(userValue, details);
        });
        
        return userWithProfile.toResult(Cause.cause(""));
    }
```

</div>

Last line need to be changed now, since `userWithProfile` can be missing. Error will be the same as in previous version
since `userWithProfile` might be missing only if value returned by `userRepository.findById(userId)` is missing:

<div style="background-color: rgb(50, 50, 50);">

```java
    public Result<UserWithProfile> getUserWithProfile(User.Id userId) {
        Option<UserWithProfile> userWithProfile = userRepository.findById(userId).map(userValue -> {
            UserProfile details = userProfileRepository.findById(userId).or(UserProfile.defaultDetails());
            return UserWithProfile.of(userValue, details);
        });
        
        return userWithProfile.toResult(Causes.cause("User with ID " + userId + " not found"));
    }
```
</div>

Finally, we can inline `details` and `userWithProfile` as they are used only once and immediately after creation:

<div style="background-color: rgb(50, 50, 50);">

```java
    public Result<UserWithProfile> getUserWithProfile(User.Id userId) {
        return userRepository.findById(userId)
            .map(userValue -> UserWithProfile.of(userValue, userProfileRepository.findById(userId)
                                                                                 .or(UserProfile.defaultDetails())))
            .toResult(Causes.cause("User with ID " + userId + " not found"));
    }
```

</div>

Note how indentation helps to group code into logically linked parts.

Let's analyze resulting code.
- Code is more concise and written for `happy day scenario`, no explicit error or `null` checks, no distraction from business logic
- There is no simple way to skip or avoid error or `null` checks, writing correct and reliable code is straightforward and natural.

Less obvious observations:
- All types are automatically derived. This simplifies refactoring and removes unnecessary clutter. If necessary, types still can be added.
- If at some point repositories will start returning `Result<T>` instead of `Option<T>`, the code will remain unchanged, except last
  transformation (`toResult`) will be removed.
- Aside replacing ternary operator with `Option.or()` method, resulting code looks a lot like if we would move code from original `return` 
  statement inside lambda passed to `map()` method.
  
Last observation is very useful to start conveniently writing (reading usually is not an issue) PFJ-style code. 
It can be rewritten into following empirical rule: _look for value on the right side_. Just compare:

<div style="background-color: rgb(50, 50, 50);">

```java
        User user = userRepository.findById(userId);    // <---- value is on the left side of the expression
```
and
```java
        return userRepository.findById(userId).map(userValue -> ...); // <---- value is on the right side of the expression
```

</div>

This rule will help us in the next section.

## Managing Variable Scopes

This section will be dedicated to various practical cases which appear while writing PFJ-style code.

### Dependent Scopes

