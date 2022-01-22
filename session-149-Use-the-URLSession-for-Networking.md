# session 149 Use the URLSession for Networking
## The whole code
In this session I focus only on Clima/Model/WeatherManager.swift file to add networking capabilities on WeatherManager struct.
Specific changes can be seen in this [GitHub commit](https://github.com/m00racle/Clima-iOS13/commit/26b3b0288fd896e8993afe5e284d0fa2740c4b3e#diff-f2b2122b5d9f25417bb073aca84aeed108839ff3e061bc79a24d62a99fb366e1)

Here is the whole code in the end :
```swift
import Foundation

struct WeatherManager{

    let apiKey = "API_SECRET"
    let weatherURL = "https://api.openweathermap.org/data/2.5/weather"

    var urlString = ""
    
    mutating func fetchWeather(cityName:String) {
        urlString = "\(weatherURL)?appid=\(apiKey)&q=\(cityName)"
//        print(urlString) not needed since I already use Unit Testto verify this function
        performRequest(rawUrlString: urlString)
    }
    
    func performRequest(rawUrlString:String){

        if let url = URL(string: rawUrlString) {
            let session = URLSession(configuration: .default)
            let task = session.dataTask(with: url, completionHandler: handle(data: response: error:))
            task.resume()
        }
    }
    
    func handle(data: Data?, response: URLResponse?, error: Error?) {

        if error != nil {
            print(error!)
            return
        }
        
        if let safeData = data {
            let dataString = String(data: safeData, encoding: .utf8)
            print(dataString)
//            note this print is just temporary; It will invoke warning since it implicitly coerced from String to Any data type for incoming UTF 8 data format.
        }   
    }
}

```
Now lets disect each changes part per part:
```swift
struct WeatherManager{
<!-- previous code... -->
    mutating func fetchWeather(cityName:String) {
        urlString = "\(weatherURL)?appid=\(apiKey)&q=\(cityName)"
//        print(urlString) not needed since I already use Unit Testto verify this function
        performRequest(rawUrlString: urlString)
    }
<!-- after code... -->
```
In the struct WeatherManager and mutating function fetchWeather, I only change the print(urlString) which is no longer needed to definition of using :
```swift
performRequest(rawUrlString: urlString)
```
Thus I need to define the function. 
I put this function still inside the WeatherManger struct:
```swift
 func performRequest(rawUrlString:String){
//        create URL:
        if let url = URL(string: rawUrlString) {

//            create URL session
            let session = URLSession(configuration: .default)
//            set the config to default since this is only focusing on giving session the ability to networking.
            
//            Give the session a task
            let task = session.dataTask(with: url, completionHandler: handle(data: response: error:))

//            Start the task:
            task.resume()
        }
        
    }
```
first let's take a look at:
```swift
//            create URL session
            let session = URLSession(configuration: .default)
```
here is the [Apple Developer docs for URLSession](https://developer.apple.com/documentation/foundation/urlsession):
An object that coordinates a group of related, network data transfer tasks. 
The whole keyword is there: network and data transfer tasks.

### Overview URLSession
The URLSession class and related classes provide an API for downloading data from and uploading data to endpoints indicated by URLs. Your app can also use this API to perform background downloads when your app isn’t running or, in iOS, while your app is suspended. 

The initialization of URLSession class require configuration as parameter. The configuration here is **.default**:  
A default session behaves much like the shared session, but lets you configure it. You can also assign a delegate to the default session to obtain data incrementally.  
The tasks within a given URL session share a common session configuration object, which defines connection behavior, like the maximum number of simultaneous connections to make to a single host, whether connections can use the cellular network, and so on. more on the Shared session in [Apple Developer docs for URLSession](https://developer.apple.com/documentation/foundation/urlsession).
```swift
//            Give the session a task
            let task = session.dataTask(with: url, completionHandler: handle(data: response: error:))
```
func dataTask(with: URL, completionHandler: (Data?, URLResponse?, Error?) -> Void) -> URLSessionDataTask
Creates a task that retrieves the contents of the specified URL, then calls a handler upon completion.   
Instance Method

**dataTask(with:completionHandler:)**  
Creates a task that retrieves the contents of the specified URL, then calls a handler upon completion. This is one of many dataTask method function. Here is the [link to Apple Docs on this instance method](https://developer.apple.com/documentation/foundation/urlsession/1410330-datatask).  
**completionHandler**  
The completion handler to call when the load request is complete. This handler is executed on the delegate queue.  
If you pass nil, only the session delegate methods are called when the task completes, making this method equivalent to the dataTask(with:) method.
This completion handler takes the following parameters:  
data  
The data returned by the server.  
response  
An object that provides response metadata, such as HTTP headers and status code. If you are making an HTTP or HTTPS request, the returned object is actually an HTTPURLResponse object.  
error  
An error object that indicates why the request failed, or nil if the request was successful.  
In this case the completionHandler parameter is a function which defined outside this function. Thus this is not Anonymous function parameter.  

```swift
//            Start the task:
            task.resume()
```
After you create the task, you must start it by calling its resume() method.
A bit strange as I expecting star() method as the reseved keyword, but when initialized the session.dataTask is in halt condition.

### Completion Handler
Since we don't define the completionHandler in the session.dataTask parameter as Anonymous function I need to define it as a stand alone function:
```swift
 func handle(data: Data?, response: URLResponse?, error: Error?) {

        if error != nil {
            print(error!)
            return
        }
        
        if let safeData = data {
            let dataString = String(data: safeData, encoding: .utf8)
            print(dataString)
//            note this print is just temporary; It will invoke warning since it implicitly coerced from String to Any data type for incoming UTF 8 data format.
        }   
    }
```
This function handle is the one designated to handle after the network finishes downloading the message. Why you need a completion handler? Well it will allow the iOS to complete this task in background.

The handlers will handle if there is an error in the networking. Which in this case just print it and then return nothing. In Swift apparently return nothing is like a break command in Python. It will take you out of the function scope altogether.

The next handler is for the data in the successful download. The main focus here is to parse the data into readable format. In this case it is to convert the data into String but with UTF-8 encoding. 

Here is the [Apple Developer documentation on String](https://developer.apple.com/documentation/swift/string).

For the moment we just print the data sent from the API..

WARNING: during upload to GitHub I made a mistake not hiding the API code into the url. I need to seaprate this and at least kept the code as constant inside the code not directly to the URL.