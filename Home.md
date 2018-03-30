Welcome to the Simple-Login-And-Registration-use-Parse wiki!

Hello,

Simple Login And Registration use back4app.com

***

Register in back4app.com and create your app.

***

You need instal Cocoa Touch and in pod file add pod 'Parse' and install this.

***

Copy your applicationId and clientKey. Change this data in appDelegate:

`func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
        let configuration = ParseClientConfiguration {
            $0.applicationId = "HERE_YOUR_APP_ID"
            $0.clientKey = "HERE_YOUR_CLIENT_KEY"
            $0.server = "https://parseapi.back4app.com"
            //            $0.isLocalDatastoreEnabled = true
        }
        Parse.initialize(with: configuration)
        return true
    }`

