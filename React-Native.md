React Native is used to write applications that run natively on iOS and Android devices.  It uses a package of tools called Expo to access the features on a mobile device, such as the camera, contacts, or accelerometer.  
React Native is written nearly the same as React for web apps with a few key differences.  One big difference is that to create an application in React Native, only native components can be used.  It includes components for many standard HTML elements with different names.

Examples
```
<img src='...' />   -->   <Image source={obj.uri} />

<p>I am text</p>   --->   <Text>I am text</Text>

<form onSubmit={() => {}}>               <TextInput
  <input onChange={() => {}} />   --->     onChangeText={() => {}}
</form>                                    onSubmitEditing={() => {}}
                                         />

```

