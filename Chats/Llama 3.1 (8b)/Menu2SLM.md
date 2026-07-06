Here is an example of how you can create a retractable side menu (navigation drawer) for a native Android application using Jetpack Compose with Material 3.

```kotlin
// NavigationDrawer.kt
@Composable
fun NavigationDrawer() {
    val scope = rememberCoroutineScope()
    var drawerState by remember { mutableStateOf(DrawerValue.Closed) }

    Scaffold(
        topAppBar = {
            TopAppBar(
                title = {
                    Text("Navigation Drawer")
                },
                navigationIcon = {
                    IconButton(onClick = { scope.launch { drawerState = DrawerValue.Opened } }) {
                        Icon(imageVector = Icons.Filled.Menu, contentDescription = "Menu")
                    }
                }
            )
        },
        bottomBar = {
            BottomAppBar(
                cutoutShape = CutoutShape.roundedCorner,
                backgroundColor = MaterialTheme.colorScheme.background
            ) {
                // Your bottom bar content here
            }
        }
    ) { paddingValues ->
        DrawerContent(drawerState, scope, paddingValues)
    }
}

@Composable
fun DrawerContent(drawerState: DrawerValue, scope: CoroutineScope, paddingValues: PaddingValues) {
    Column(
        modifier = Modifier
            .fillMaxWidth()
            .padding(paddingValues),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        // Section 1
        Text("Section 1", style = MaterialTheme.typography.titleLarge)
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .clickable(onClick = { scope.launch { drawerState = DrawerValue.Closed } }),
            horizontalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            Text("Home")
            Text("Promotions")
            Text("My Orders")
            Text("My Cart")
        }

        // Visual divider
        Divider(
            modifier = Modifier
                .fillMaxWidth()
                .height(IntrinsicSize.Max),
            color = MaterialTheme.colorScheme.onBackground,
            thickness = 1.dp
        )

        // Section 2
        Text("Section 2", style = MaterialTheme.typography.titleLarge)
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .clickable(onClick = { scope.launch { drawerState = DrawerValue.Closed } }),
            horizontalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            Text("My Account")
            Text("Logout")
        }
    }
}
```

```kotlin
// MainActivity.kt
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MyApp()
        }
    }
}

@Composable
fun MyApp() {
    MaterialTheme {
        NavigationDrawer()
    }
}
```

This code will create a navigation drawer with two sections, each containing several items. The interface follows Material Design guidelines.

Note: This is just an example and you may need to adjust it according to your specific requirements.

To compile this code, make sure you have the following files in your project:

* `NavigationDrawer.kt`
* `MainActivity.kt`

Also, ensure that you have the necessary dependencies in your `build.gradle` file:
```groovy
dependencies {
    implementation 'androidx.compose.ui:ui:1.2.0'
    implementation 'androidx.compose.material3:material3:1.2.0'
    implementation 'androidx.compose.runtime:runtime:1.2.0'
}
```
This code will create a navigation drawer with two sections, each containing several items. The interface follows Material Design guidelines.

Note: This is just an example and you may need to adjust it according to your specific requirements.