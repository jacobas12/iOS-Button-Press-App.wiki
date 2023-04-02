Welcome to the iOS-Button-Press-App wiki!
Below is my code for the project:

//
//  ContentView.swift
//  ButtonPress
//
//  Created by Allison Jacob on 4/2/23.
//

import SwiftUI

struct ContentView: View {
    @State var count = 0
    var body: some View {
        
        VStack {
            
            Text("Button Count: \(count)")
                            .font(.title)
                        Button(action: {
                            self.count += 1
                        }) {
                            Text("Press me!")
                                .font(.headline)
                                .foregroundColor(.white)
                        }
                        
            }
        .padding()
        .background(Color.pink)
        
    }
       
}

struct ContentView_Previews: PreviewProvider {
    static var previews: some View {
        ContentView()
    }
}