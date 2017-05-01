# Styles (and colors)
## When to use global styles
So the global styles for the RNApp are in _app/config/styles/_ and in there we have our frequently used colors that if we change a color for something it will change throughout the app without doing anything but changing the global styles variable. 

It's the same deal as importing and using images so look at that



# DEVICE_WIDTH and DEVICE_HEIGHT
import them with styles from _app/config/styles/_... Don't create a new instance when there is a global one so just import

_import { colors,DEVICE_WIDTH,DEVICE_HEIGHT } from '../../config/styles'; _
