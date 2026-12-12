---
layout: layouts/docs.njk
title: Navigation bar
section: Android
subsection: Layouts
theme: Layouts
---

The navigation bar lets users move between the main sections of the app. On larger screens, such as tablets and unfolded foldable phones, it becomes a navigation rail or drawer.

![Screenshot of a navigation bar at the bottom of a phone screen with 3 items: 'Home', which is selected and shown in blue with a pale blue highlight behind the icon, 'Messages' with a red badge showing 3, and 'Profile'](/assets/images/android/navigation-bar.png)

## When to use

Use the navigation bar on the top-level screens of the app, to switch between its main sections.

## When not to use

Do not use the navigation bar to move between screens within a section, or to step through a task. Use lists, buttons and the back button for these.

Do not show the navigation bar during a task, such as ordering a prescription, or on a screen presented as a full-screen dialog.

Whether the NHS App uses a navigation bar is still being decided. Check with the NHS App team before using it.

## How it works

The navigation bar is based on the [Material 3 navigation bar](https://m3.material.io/components/navigation-bar/overview). Each item has an icon and a label. The selected item is shown in blue, with a bold label and a highlight behind the icon.

`NHSNavigationSuiteScaffold` chooses how to show the items based on the width of the window, using Material 3 [adaptive navigation](https://developer.android.com/develop/ui/compose/layouts/adaptive/build-adaptive-navigation):

- a navigation bar at the bottom of the screen on phones
- a navigation rail at the side of the screen on small tablets and unfolded foldable phones
- a navigation drawer on large tablets

![Screenshot of a tablet screen with a navigation rail down the left side showing 'Home' selected, 'Messages' with a red badge showing 3, and 'Profile', next to the large heading 'Home'](/assets/images/android/navigation-rail.png)

The phone gives a short vibration when the user taps an item.

## How to use

Use `NHSNavigationSuiteScaffold` around the app's navigation host. Pass it the items, the route of the selected item, and what to do when an item is tapped.

```kotlin { .nhsuk-code--button }
val items = listOf(
    NHSNavItem("Home", "home", Icons.Filled.Home, Icons.Outlined.Home),
    NHSNavItem("Messages", "messages", Icons.Filled.Email, Icons.Outlined.Email, badgeCount = 3),
    NHSNavItem("Profile", "profile", Icons.Filled.Person, Icons.Outlined.Person),
)

NHSNavigationSuiteScaffold(
    items = items,
    selectedRoute = selectedRoute,
    onItemSelected = { navItem -> navController.navigate(navItem.route) },
    showNavigation = showNavigation
) {
    NavHost(navController, startDestination = "home") {
        // the app's screens
    }
}
```

Each `NHSNavItem` has a label, a route, an icon for when it is selected and an icon for when it is not. Use a filled icon for the selected state and an outlined icon for the unselected state.

Use 3 to 5 items. Keep each label to one short word.

### Hiding the navigation bar

Set `showNavigation = false` to hide the navigation bar, for example while the user is in a task. The content stays in the same place, so screen transitions still work.

### Badges

Use `badgeCount` to show a number on an item, such as the number of unread messages.

Use `hasNews = true` to show a small dot without a number.

Only use badges for things the user needs to act on.

### Bottom navigation bar only

`NHSBottomNavigationBar` is the same navigation bar without the adaptive behaviour. It always shows at the bottom of the screen, whatever the window size.

```kotlin { .nhsuk-code--button }
Scaffold(
    bottomBar = {
        NHSBottomNavigationBar(
            items = items,
            selectedRoute = selectedRoute,
            onItemSelected = { navItem -> navController.navigate(navItem.route) }
        )
    }
) { padding ->
    // the rest of the screen
}
```

Use `NHSNavigationSuiteScaffold` instead, so the app works well on tablets and foldable phones.

## Accessibility

This component supports font scaling, dark mode, high contrast and TalkBack.

At large text sizes, the labels get bigger. Keep labels short, so they still fit.

![Screenshot at 200% text size of the navigation bar with larger 'Home', 'Messages' and 'Profile' labels](/assets/images/android/navigation-bar-large-text.png)

TalkBack reads out each item's label and whether it is selected.

## Research

If your team has tested the navigation bar with users, please [share your research findings](/community/share-findings/).
