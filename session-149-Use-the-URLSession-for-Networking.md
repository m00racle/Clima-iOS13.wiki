# session 149 Use the URLSession for Networking

In this session I focus only on Clima/Model/WeatherManager.swift file to add networking capabilities on WeatherManager struct.

```swift
//
//  WeatherManager.swift
//  Clima
//
//  Created by Yanuar Heru on 16/01/22.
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
//            NOTE: I use if let url to denotes that in the older XCode the URL data type is optional thus requires if to ensure the url is a valid URL data type.
            
//            create URL session
            let session = URLSession(configuration: .default)
//            set the config to default since this is only focusing on giving session the ability to networking.
            
//            Give the session a task
            let task = session.dataTask(with: url, completionHandler: handle(data: response: error:))
//            choose the reserved dataTask function which has completionHandlers
//            I use external function to define completionHandlers (func handle below)
//        NOTE: I give each handle only data: respons: error: ti justify that I will use their system to throw the appropriate parameters. LEARN MORE on this.
//            put the session return into variable named task to initiate and resume later on.
            
//            Start the task:
            task.resume()
//            why resume and not start? well because as said earlier when instantiated this session is in halt barely start but by default the system set it in halt
            
        }
        
    }
    
    func handle(data: Data?, response: URLResponse?, error: Error?) {
    //            what is completionHandler for? Well this alloews multi process run while eaiting our data fetching in the background. Only when the task is finished the completion handler will notify the system.
//        this function must handle fetched data if it completed the fetch process
//        handle response from server
//        handle errors
//        but note that if data comes error then null and vice versa thus each parameters are given optional (?) status.
        
        if error != nil {
            print(error!)
            return
//            RETURN without anything after it means break and stop out of this function
        }
        
//        no error then proceed to parse the data (remember it comes in format looks like JSON):
        if let safeData = data {
//            parse it first:
            let dataString = String(data: safeData, encoding: .utf8)
//            parsing the String from safeData with encoding of UTF 8
            print(dataString)
//            note this print is just temporary; It will invoke warning since it implicitly coerced from String to Any data type for incoming UTF 8 data format.
        }
        
    }
    
    
}

```