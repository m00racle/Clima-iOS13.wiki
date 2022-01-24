# Session 151 JSON Decoding
Here some things need to be fixed on the program:
- [x] Fix the unit to show metrics units rather than imperials
- [x] Test the Firefox JSON viewer if it can be used to find the path of JSON object from its root.
    - the test shows that Mozilla default JSON viewer does not have this feature but its beatify structure viewer still makes it easy to comb over the JSON data structure
- [x] try to solve the test challenge decode the description (on weather) node 

![challenge:weather_description](./images/weather-description.png)

As you can see the data is sit behind an index 0. Which in the Struct it cannot be used as struct name.

Solution: this is originally a JSON array which is ["id":802, "main"="Clouds,...]

Thus it has to be denoted as array: [weather] and then make new struct called weather which has id, main, description.

Note for units fix:
```swift
urlString = "\(weatherURL)?appid=\(apiKey)&q=\(cityName)&units=metric"
```

## Make closure to the WeatherManager
```swift
 func performRequest(rawUrlString:String){
        //        create URL:
        if let url = URL(string: rawUrlString) {
            
            let session = URLSession(configuration: .default)
           
            let task = session.dataTask(with: url) { (data, response, error) in
                if error != nil {
                    print(error!)
                    return
                }
               
                if let safeData = data {
                    // parse the JSON data here:
                    self.parseJSON(weatherData: safeData)
                    
                }
            }
            
            task.resume()
            
        }
        
    }
```
This is the function inside the WeatherManager struct. The closure here is located in the :
```swift
let task = session.dataTask(with: url) { (data, response, error) in
    if error != nil {
        // handle the errors
    }
    
    if let safeData = data {
        // parse the JSON data here:
    }
}
```
This closure is call trailing closure. 
Because all the function body in trailing the main call to the session.dataTask, not inside its parameter arguments.

## Parsing JSON
The next task is how to parse JSON formatted data into useful data.
The command to parseJSON is done here:
```swift
self.parseJSON(weatherData: safeData)
```
Note that parseJSON is not built in function, it is custom made function outside the performRequest function.

Thus, the self keyword must be provided since the function calling this outside function is inner closure (anonymous function).

Here is the parseJSON fucntion:
```swift
func parseJSON(weatherData: Data) {
        let decoder = JSONDecoder()
        
        // NOTE: use the decoder to decode the JSON response message
        do {
            let decodedData = try decoder.decode(WeatherData.self, from: weatherData)
            
            print(decodedData.main.temp)
        } catch {
            print(error)
        }
        
    }
```
NOTE: this is a bit confusing since we already have WeatherData but not exactly a data .... thus we make a new struct named WeatherData. Is this a redundancy?
NO it is not, the weatherData here is a variable name not a type. The type is Data

Next we build (instatiate) a JSONDecoder, which is a [class built in into the XCode library](https://developer.apple.com/documentation/foundation/jsondecoder).

However, to use JSONDecoder we need to create an object type that will define the data structre once it has been decoded from JSON.
This is where the clear JSON formatted data from the server needs to be studied first in order for us developer to know the data structure.
JSON data comes in a key value pair dictionary like format but in slim package. 
In order to extract information we need to make object in similar form which is why we need WeatherData struct which called using this command:
```swift
do {
    let decodedData = try decoder.decode(WeatherData.self, from: weatherData)
    
    print(decodedData.main.temp)
} catch {
    print(error)
}
```
Okay let's learn first about do { try and catch } first, this is the block to mitigate if the error is occured when decoding JSON data.
In this example when error occurs just print it.

If no error the try to decode the JSON data using the decoder (instance of JSONDecoder class), using structure provieded by WeatherData struct. WeatherData struct here is used as type for once thus it comes in WeatherData.self syntax.

Now we will learn about the WeatherData struct

## WeatherData struct
WeatherData struct is placed in a new file in the Model directory called WeatherData.swift.
This is because the WeatherData needs other struct to build additinal type needed for the additional nodes in the JSON data.

It is a good idea to take a look what a JSON data looks like in raw format:
![json-data-raw](./images/json-data-solo.png)
It is full of key value pair data and some of those are in array forms. Thus it takes special treatment to extract information from.

Here is in more readable formate of the same JSON data:

![readable-json-data](./images/readable-json-data.png)

Now back to the code:
```swift
import Foundation

struct WeatherData: Decodable {
    
    let name: String
    
    let main: Main
    
}

struct Main: Decodable {
    let temp: Double
    // NOTE: since Double is a primitive data type it is not required to make a new struct to define this type
}
```
NOTE: Decodable is a protocol that state that our struct is decodable for example comes in JSON format.
[learn more about Decodable.](https://developer.apple.com/documentation/swift/decodable/)

Okay in this file, the most important thing is not the struct name!! The struct name as String and Main is just to define a type!! 
It is the variable name such as let name: String, and let main: Main that must be the same as in the JSON data keys!!

As expected the WeatherData struct represent the root level of the JSON data dictionary.
In the case of temp data in above JSON data example is nested inside the main key thus from the root I need to access the main data first.
Since I already declare that main variable is a type of Main then I search the Main struct for any variable existed inside the struct.
In this case we only define temp but if more you need you can put it here and declare the approproate type to store the data. 
Since temp data is numeric with decimal it is safe to assume Double type of data.

Since we already have the access to data structure temp, we can call it:
```swift
print(decodedData.main.temp)
```
which will print the main.temp (temperature) data fetch from decoded JSON data from the API.

### Challenge: extract data from JSON array
In the JSON data example above, description is a data inside an array with the key weather. 
As we cannot put 0 as struct name to declare type of JSON data structure thus we need to treat this as an array.

Thus inside the WeatherData.swift we make a new struct for a type:
```swift
struct WeatherArray: Decodable {
    let description: String
}
```
Note I put the struct name as Weather array not weather as the key in the JSON data suggested! This is because the name of the struct is for type referrence not data!
Now I change the WeatherData struct to accomodate this:
```swift
struct WeatherData: Decodable {
    
    let name: String
    
    let main: Main

    // add variable weather and declare it as type array of WeatherArray
    let weather: [WeatherArray]
    
}
```
see I put [] to denotes WeatherArray as an array and I make sure weather is the same spelling as in the JSON data key.
Finally I can call it from the WeatherManager class in WeatherManager.swift:
```swift
func parseJSON(weatherData: Data) {
        let decoder = JSONDecoder()
        
        do {
            let decodedData = try decoder.decode(WeatherData.self, from: weatherData)
            //this is the main focus on this challenge calling a JSON Array by index!
            print(decodedData.weather[0].description)
        } catch {
            print(error)
        }
        
    }
```
Note that I put index [0] when calling the weather because it is an array!

## The whole final code
after challenge:
```swift
//
//  WeatherData.swift
//  Clima
//
//  Created by Yanuar Heru on 24/01/22.
//  Copyright © 2022 App Brewery. All rights reserved.
//

import Foundation

struct WeatherData: Decodable {
    
    let name: String
    
    let main: Main
    
    let weather: [WeatherArray]
}

struct Main: Decodable {
    let temp: Double
    
}

struct WeatherArray: Decodable {
    let description: String
}
```
calling from WeatherManager:
```swift
//
//  WeatherManager.swift
//  Clima
//
//  Created by Yanuar Heru on 24/01/22.
//  Copyright © 2022 App Brewery. All rights reserved.
//

import Foundation
struct WeatherManager{
    let apiKey = "f8715d89da920a6b7b9890773d5b8a58"
    let weatherURL = "https://api.openweathermap.org/data/2.5/weather"
    
    var urlString = ""
    
    mutating func fetchWeather(cityName:String) {
        urlString = "\(weatherURL)?appid=\(apiKey)&q=\(cityName)&units=metric"
        
        performRequest(rawUrlString: urlString)
    }
    
    func performRequest(rawUrlString:String){
        //        create URL:
        if let url = URL(string: rawUrlString) {
            
            let session = URLSession(configuration: .default)
           
            let task = session.dataTask(with: url) { (data, response, error) in
                if error != nil {
                    print(error!)
                    return
                }
               
                if let safeData = data {
                    // parse the JSON data here:
                    self.parseJSON(weatherData: safeData)
                    
                }
            }
            
            task.resume()
            
        }
        
    }
    
    func parseJSON(weatherData: Data) {
        let decoder = JSONDecoder()
        
        do {
            let decodedData = try decoder.decode(WeatherData.self, from: weatherData)
            //this is the main focus on this challenge calling a JSON Array by index!
            print(decodedData.weather[0].description)
        } catch {
            print(error)
        }
        
    }
    
}
```