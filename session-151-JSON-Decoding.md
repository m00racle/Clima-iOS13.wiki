# Session 151 JSON Decoding
Here some things need to be fixed on the program:
- [] Fix the unit to show metrics units rather than imperials
- [x] Test the Firefox JSON viewer if it can be used to find the path of JSON object from its root.
    - the test shows that Mozilla default JSON viewer does not have this feature but its beatify structure viewer still makes it easy to comb over the JSON data structure
- [] try to solve the test challenge decode the description (on weather) node 

![challenge:weather_description](./images/weather-description.png)

As you can see the data is sit behind an index 0. Which in the Struct it cannot be used as struct name.

Solution: this is originally a JSON array which is ["id":802, "main"="Clouds,...]

Thus it has to be denoted as array: [weather] and then make new struct called weather which has id, main, description.

Note for units fix:
```swift
urlString = "\(weatherURL)?appid=\(apiKey)&q=\(cityName)&units=metric"
```


## The whole code
.Model/WeatherManager.swift:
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
    //    put the URL address minus the q parameter for the city to search
    //    use variable name weatherURL =
    let apiKey = "f8715d89da920a6b7b9890773d5b8a58"
    let weatherURL = "https://api.openweathermap.org/data/2.5/weather"
    //    NOTE: I need to make var urlString variable here as higher scope to enbale this variable as test variable later on.
    var urlString = ""
    
    //    add new function to get city weather data
    //    func name fetchWeather(cityName:String)
    mutating func fetchWeather(cityName:String) {
        urlString = "\(weatherURL)?appid=\(apiKey)&q=\(cityName)"
        //        print(urlString) not needed since I already use Unit Testto verify this function
        performRequest(rawUrlString: urlString)
    }
    
    func performRequest(rawUrlString:String){
        //        create URL:
        if let url = URL(string: rawUrlString) {
            //            create URL session
            let session = URLSession(configuration: .default)
            // set the config to default since this is only focusing on giving session the ability to networking.
            
            //            Give the session a task
            //            let task = session.dataTask(with: url, completionHandler: handle(data: response: error:))
            let task = session.dataTask(with: url) { (data, response, error) in
                if error != nil {
                    print(error!)
                    return
                    //            RETURN without anything after it means break and stop out of this function
                }
                //        no error then proceed to parse the data (remember it comes in format looks like JSON):
                if let safeData = data {
                    // parse the JSON data here:
                    self.parseJSON(weatherData: safeData)
                    // NOTE: self is needed since this is inner function (closures) that uses the dataTask method to capture objects in the upper function scope?
                }
            }
            
            task.resume()
            
        }
        
    }
    
    func parseJSON(weatherData: Data) {
        // NOTE: this is a bit confusing since we already have WeatherData but not exactly a data .... thus we make a new struct named WeatherData. Is this a redundancy?
        
        // NOTE: we make out decoder:
        let decoder = JSONDecoder()
        // NOTE: meaning we can jsut initialize a JSONDecoder and use it to decode the whole message right?
        // todo: read more on JSONDecoder
        
        // NOTE: use the decoder to decode the JSON response message
        do {
            let decodedData = try decoder.decode(WeatherData.self, from: weatherData)
            // NOTE: as decodedData is type WeatherData thus it has property called name. Let's check it out:
            // print(decodedData.name)
            //NOTE: NOW for more difficult task to get a temperature data:
            print(decodedData.main.temp)
        } catch {
            print(error)
        }
        // nOTE: this is why I need a struct of WeatherData because decode requires the Decodeable protocol implementation object.
        // WARNING; in this instance the decode wants type not the WeatherData struct object itself thus it should be passed as argument as WeatherData.self for now!
        // the decode.form parameter is filled wiht the parseJSON weatherData parameter argument: thus from: weatherData.
        
        // WARNING: decoder.decode throw error which must be handled with try do block:
        
        // NOTE: decodedData is variable (or constant) set to capture the decoded weather data
    }
    
}
```
.Model/WeatherData.swift:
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
    // NOTE: Decodable is a protocol that state that our struct is decodable for example comes in JSON format.
    // todo: learn more about Decodable.
    let name: String
    
    // NOTE: for the first trial we will use the name data only just to make sure JSON decoding is a success.
    // todo: find out if this is a default way of decoding JSON format response in Xcode.
    // NOTE: now let's add another data which is deeper in JSON
    let main: Main
    // NOTE: in the JSON data the main is an object which consist of another dict like data which is not defined
    // thus we defined here as Main and put it into a new struc called Main which must be also Decodable!
}

struct Main: Decodable {
    let temp: Double
    // NOTE: since Double is a primitive data type it is not required to make a new struct to define this type
}
```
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
    //    put the URL address minus the q parameter for the city to search
    //    use variable name weatherURL =
    let apiKey = "f8715d89da920a6b7b9890773d5b8a58"
    let weatherURL = "https://api.openweathermap.org/data/2.5/weather"
    //    NOTE: I need to make var urlString variable here as higher scope to enbale this variable as test variable later on.
    var urlString = ""
    
    //    add new function to get city weather data
    //    func name fetchWeather(cityName:String)
    mutating func fetchWeather(cityName:String) {
        urlString = "\(weatherURL)?appid=\(apiKey)&q=\(cityName)&units=metric"
        //        print(urlString) not needed since I already use Unit Testto verify this function
        performRequest(rawUrlString: urlString)
    }
    
    func performRequest(rawUrlString:String){
        //        create URL:
        if let url = URL(string: rawUrlString) {
            //            create URL session
            let session = URLSession(configuration: .default)
            // set the config to default since this is only focusing on giving session the ability to networking.
            
            //            Give the session a task
            //            let task = session.dataTask(with: url, completionHandler: handle(data: response: error:))
            let task = session.dataTask(with: url) { (data, response, error) in
                if error != nil {
                    print(error!)
                    return
                    //            RETURN without anything after it means break and stop out of this function
                }
                //        no error then proceed to parse the data (remember it comes in format looks like JSON):
                if let safeData = data {
                    // parse the JSON data here:
                    self.parseJSON(weatherData: safeData)
                    
                }
            }
            
            task.resume()
            
        }
        
    }
    
    func parseJSON(weatherData: Data) {
        // make new JSONDecoder instance here:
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