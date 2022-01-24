# Closures
*Closures* are self contained blocks of functionality that can be passed around and used in your code. 
Closures in Swift are similar to ***blocks*** in C and Objective-C and to ***lambda*** in other programming languages.
Thus, most likely we are dealing with anonymous function here guys.

source: [Closures Swift Doc](https://docs.swift.org/swift-book/LanguageGuide/Closures.html)

PS: Learn more from this deocumentation.

Closures can capture and store reference to any constants and variables from the context in which they're defined.
This is known as closing over those constants and variables. Swift handles all of the memory management of capturing for you.

Global and nested functions are actually specials cases of closures.

The one we want to talk about is Closure Expression. Here is the syntax.  
![closure-syntax](./images/closure-syntax.png)  

Here is one example how to use closure expression:  
![closure-example](./images/closure-example.png)

Now let's dissect the code above.
At first there is a instance methof of class names called sorted. And its specification should be like:
```swift
func sorted(by:(s1: String, s2: String)->Bool) -> [String]
```
meaning this function takes by as paramter which data type is defined by anonymous function which handles two string parameters and returns a boolean.  
To use this you need to call thefunction as:
```swift
let reversedNames = names.sorted(by: {(s1:String, s2:String) -> Bool in return s1>s2})
````
The main focus here is the ***in*** reserved keyword.
Like in Javascript you define anonymous function using -> but here in Swift -> is used to set the expected output on this function.

Thus, in the previous session 149 the URLSession dataTask method can be defined as:
```swift
//            Give the session a task
            let task = session.dataTask(with: url, completionHandler: handle(data: response: error:))
```
as the handler is defined on stand alone function as:
```swift
 func handle(data: Data?, response: URLResponse?, error: Error?) {

        if error != nil {
            print(error!)
            return
        }
        
        if let safeData = data {
            let dataString = String(data: safeData, encoding: .utf8)
            print(dataString)
        }   
    }
```
Now how about we try to define the handler as closure expression:
```swift
//   Give the session a task
    let task = session.dataTask(with: url, completionHandler: {(data:Data?, response: URLResponse?, error: Error?) -> Void in 
    (error != nil)? print(error!) : print(String(data: data, encoding: .utf8)) })
```
I think this is must be verified later on session 151.

## Trailing Closures
This part is important since in our project the original handler are more complicated than the single line definition in the above example. 
Moreover, the anonymous function or Closure in this case should return void but in other example maybe they are not as simple.
Thus for more complicated definition of the closure we need ***Trailing Closures***.
```swift
    func someFunctionThatTakesAClosure(closure: () -> Void) {
        // function body goes here
    }

    // Here's how you call this function without using a trailing closure:

    someFunctionThatTakesAClosure(closure: {
        // closure's body goes here
    })

    // Here's how you call this function with a trailing closure instead:

    someFunctionThatTakesAClosure() {
        // trailing closure's body goes here
    }
```
The example on our project above is the complete but still not trailing. 
Let's modify it to use trainiling function body
```swift
//   Give the session a task
    let task = session.dataTask(with: url, completionHandler: (data:Data?, response: URLResponse?, error: Error?) -> Void ) {
        if error != nil {
            print(error!)
            return
        }
        
        if let safeData = data {
            let dataString = String(data: safeData, encoding: .utf8)
            print(dataString)
        }   
    }
```
but using the $in$ keyword in trailing closures apparently also allowed:
```swift
//   Give the session a task
    let task = session.dataTask(with: url, completionHandler: {(data:Data?, response: URLResponse?, error: Error?) -> Void in
        if error != nil {
            print(error!)
            return
        }
        
        if let safeData = data {
            let dataString = String(data: safeData, encoding: .utf8)
            print(dataString)
        }   
    })
```
The main focus on this closures is to give an anonymous function to define customize procedures whenever the main method is called.
I am still more comfortable to use multi line coded function body but still not trailing in the second example from above comparison.
I think it will make it clearer that it is a anonymous closures created just to handle the parameter as argument to main method calls.

## Capturing Values
The most important concept to be understand when learning about anonymous function is how they able to capture values from their sorrounding context.
This is most confusing concept since most anonymous function and closures are defined in inline format thus it lacks information about parameters and arguments.

A closure can capture constants and variables from the surrounding context in which it's defined.
The closure can then refer to and modify the values of those constants and varaiables from within its body, **even if the original scope that defined the constant and variables no longer exists**.

In swift, the simplest form of a closure that can capture values in a nested function, written within the body of another function. 
Nested function can capture any of ites outer function's arguments and can also capture any constants and variables defined within the outer functions.
This is what makes nested function confusing as the scope on their variables is not really clear sometimes. Like in the example:
```swift
reversedNames = names.sorted(by: { $0 > $1 } )
```
Here is one example on inner nested function in action using variable located in the scope of the outer function:
```swift
    func makeIncrementer(forIncrement amount: Int) -> () -> Int {
        var runningTotal = 0
        func incrementer() -> Int {
            runningTotal += amount
            return runningTotal
        }
        return incrementer
    }
```
now focus first on the on the makeIncrementer function declaration:
```swift
func makeIncrementer(forIncrement amount: Int) -> () -> Int {
```
This function returns $( \ )->Int$ meaning this makeIncrementer is a higher order function which returns a function instead a simple type like Int as their result of procedures.
In this case the function returned is the incrementer fucntion which defined how much total running needed for the incrments to produce.

the makeIncrementer function defines an integer variable called runningTotal to store the current running total of the incrementer that will be returned. 
Also it has one parameter amount which is also an integer.
Now the function incrementer itself inside the main function makeIncrementer function does not have argument nor parameters declared. 
Also there are no inner variable defined but still the inner function is able to use the runningTotal and amount variables.
This is because makeIncrementer as higher order function have its scope on variables runningTotal and amount variables. 
This higher order scope can be accessed by inner function such as incrementer in this example, thus it can use runningTotal and amount variables.

## Reference Type and Value Type
One other concept that keep coming up on programming are reference type and value type.  
Learn more about this definitions!