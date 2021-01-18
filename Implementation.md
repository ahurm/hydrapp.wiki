### Functionality
The application has been developed to monitor daily hydration. The amount of hydration is calculated based on age and weight. The calculation is based on the [table](https://verneri.net/yleis/nesteen-tarve) which is based on the [Finnish Food Authority's National Nutrition Council](https://www.ruokavirasto.fi/en/themes/healthy-diet/national-nutrition-council/)'s [Recommendation for nutritional treatment](https://www.ruokavirasto.fi/globalassets/teemat/terveytta-edistava-ruokavalio/ravitsemus--ja-ruokasuositukset/ravitsemushoito_netti_2.painos.pdf). The user sees information about their drinking during the day such as what is the average size of the drink, how much has been drunk in total and how much is needed for the daily goal. The new session starts when the calendar day changes. Each drink is stored with a timestamp on the Firebase. The log view shows 20 most recent log entries. Settings can be changed at any time. The nickname can be changed, the weight dropped or the age changed after the birthday. The user can delete all data stored by the application from the local memory of the mobile device and the Firebase database by pressing the "Clear" button. After that, no saved data is left from the user and it is completely safe to remove the application.


[![combination.jpg](https://gitlab.labranet.jamk.fi/N4970/mobile-project/-/raw/master/images/combination.jpg)](https://gitlab.labranet.jamk.fi/N4970/mobile-project/-/raw/master/images/combination.jpg)


### Development
The application was developed with React Native and using external packages. It uses the mobile device's local memory to store settings and the drink log is stored in the cloud in the Firebase database. The application has been tested with Android emulator, OnePlus 5T and Huawei Honor 10 and with Android versions 9 and 10.  
Main subjects were:
* React Native framework
* Firebase Realtime Database
* JavaScript
* CSS
* Sequence and parallel programming with promises

External npm packages:
* [AsyncStorage](https://github.com/react-native-async-storage/async-storage) used to store user settings in the local memory of the mobile device.
* [Firebase](https://github.com/firebase/firebase-js-sdk) used to handle storing and querying data from Firebase Realtime Database.
* [Vector Icons](https://github.com/oblador/react-native-vector-icons) used to handle icons.
* [Toast messages](https://github.com/calintamas/react-native-toast-message#readme) used to handle toast messages.
* [Native Base](https://nativebase.io/) UI is built mostly with Native Base components.
* [Victory Native](https://github.com/FormidableLabs/victory-native) animated hydration meter is built with VictoryPie component.
* [React Navigation](https://reactnavigation.org/) used to build navigation.
* [Modal](https://github.com/react-native-modal/react-native-modal) used to make "Add drink" modal.
* [Slide](https://github.com/callstack/react-native-slider) used to add slider to "Add drink" modal.

#### Component tree
This is a component tree of self-made React Native components to visualize structure of the application.  

[![ComponentTree.png](https://gitlab.labranet.jamk.fi/N4970/mobile-project/-/raw/master/images/ComponentTree.png)](https://gitlab.labranet.jamk.fi/N4970/mobile-project/-/raw/master/images/ComponentTree.png)

#### Database
The application uses Firebase Realtime Database which uses JSON objects. The visualization of the database is shown below.  

[![DatabaseDiagram.jpg](https://gitlab.labranet.jamk.fi/N4970/mobile-project/-/raw/master/images/DatabaseDiagram.jpg)](https://gitlab.labranet.jamk.fi/N4970/mobile-project/-/raw/master/images/DatabaseDiagram.jpg)


[<- Back](https://gitlab.labranet.jamk.fi/N4970/mobile-project/-/wikis/Plan) | [Next ->](https://gitlab.labranet.jamk.fi/N4970/mobile-project/-/wikis/Outro)
>* **Matias Ruha**
>* **N4970**
>* **TTV19SMM**