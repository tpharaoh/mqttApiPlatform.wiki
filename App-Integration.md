# App Integration
### background
I have used VueJS and capacitor for many recent apps. Capacitor will track phone sensors in plain JS and will integrate with push notifications

### Use for push notification
```PushNotifications.addListener('registration', token => {
  Device.getInfo().then(result=>{
    var myStorage = window.localStorage;
    myStorage.removeItem('pushSet')
    myStorage.setItem('platform', result.platform)
    myStorage.setItem('pushId', token.value)
  });
})
```
I used a piece of code like the above on app load, and after login I posted that data to my API. Then I can do app pushes

### send telemetry
Since the telemetry is really any data over MQTT, nothing stops phone sensors from sending on MQTT. All the rest of the platform features would still work

### receive updates
Using mercure from @dunglas you can also with just a few lines of code subscribe to telemetry in your app. see mercure.rocks