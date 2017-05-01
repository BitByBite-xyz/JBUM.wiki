# Images
### Adding them!

Add the image file to _/app/images/_, then create a reference to it in _/config/images/_ so every image can be used with one import.

### importing and implementation!

`import images from '../config/images';`

//implementation from _/screens/signin/signin.js_
```javascript
        <GenericTextInput
          source={**images.usernameImg**}
          placeholder="Username"
          onChangeText={(email) => updateState({ email })}
        />
        <GenericTextInput
          source={**images.passwordImg**}
          placeholder="Password"
          onChangeText={(password) => updateState({ password })}
          secureTextEntry
          borderTop
        />
```

!!!NO MORE OF DIS import usernameImg from 

`import '../../images/username.png'; `
`import passwordImg from '../../images/password.png';`