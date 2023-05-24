# Starting
* `cd ios` then `pod install`
* `cd ..` then `yarn ios` to run the ios simulator

# Differences from React
## Structure
 - `<SafeAreaView>` is needed as a wrapper on screens because of different features on different phones
 - `<View>` instead of `<div>`
 - `<TouchableOpacity>` can be used for anything that needs an `onPress`
 - Scrolling is only part of some elements like FlatList/FlashList, ScrollView, SectionList

## CSS
 - Cannot use psuedo selectors like _:first-child_
 - all selectors must be camelCase
 - everything by default is `display: flex` and `flex-direction: column`
 - if you need the screen dimensions, you can use `const width = Dimensions.get('screen').width;`

## Navigation
 - Navigation is structured like folder structure. If you're in a child navigator, then you have to go to parent navigator to switch to others on that level.
 - `onPress={() =>
                  navigation.getParent()?.getParent()?.push('MyNavigator', {
                    screen: 'Profile',
                  })
                }>`

