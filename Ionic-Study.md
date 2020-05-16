Welcome to the covid-tracker wiki!
This section consists of all the ionic studies conducted by Nandini.

1.@ionic/angular combines the core Ionic experience with the tooling and APIs that are tailored to Angular Developers.
2.Ionic supports Angular 6.0.0 and above

---->TO Get Started first we need to Download:
     Download Required Tools:   1.Node.js for interacting with the Ionic ecosystem. Download the LTS version.
                                2. A code editor for... writing code! We are fans of Visual Studio Code.
                                3.Command-line interface/terminal (CLI).

    Install Ionic Tooling:      npm install -g @ionic/cli native-run cordova-res
     
    To Create App:             1. ionic start Covid-tracker tabs --type=angular --capacitor
                               2. npm install @ionic/pwa-elements(Some Capacitor plugins, including the Camera                     
                               API, provide the web-based functionality and UI ) It's a separate dependency, so                  
                               install it.
                               3.Next, import @ionic/pwa-elements by editing src/main.ts.
                              

                               import { defineCustomElements } from '@ionic/pwa-elements/loader';

                               // Call the element loader after the platform has been bootstrapped
                               defineCustomElements(window);
                              4.To run the app: run the command--->ionic serve
                               
