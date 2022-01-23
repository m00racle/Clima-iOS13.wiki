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