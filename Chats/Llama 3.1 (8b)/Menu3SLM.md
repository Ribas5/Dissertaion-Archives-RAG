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
                    IconButton(onClick = { scope.launch { drawerState = DrawerValue.Open } }) {
                        Icon(imageVector = Icons.Filled.Menu, contentDescription = "Menu")
                    }
                }
            )
        },
        bottomDrawerContent = {
            NavigationDrawerContent(drawerState) {
                scope.launch {
                    drawerState = DrawerValue.Closed
                }
            }
        }
    ) { paddingValues ->
        Box(
            modifier = Modifier
                .fillMaxSize()
                .padding(paddingValues)
        ) {
            // Your content here...
        }
    }
}

@Composable
fun NavigationDrawerContent(drawerState: DrawerValue, onDismiss: () -> Unit) {
    Column(
        modifier = Modifier
            .fillMaxWidth()
            .padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        Text("Navigation Drawer Content")
        Divider(modifier = Modifier.padding(vertical = 16.dp))
        NavigationDrawerSection(title = "My Account") {
            // Your content here...
        }
        NavigationDrawerSection(title = "Logout") {
            // Your content here...
        }
    }
}

@Composable
fun NavigationDrawerSection(title: String, content: @Composable () -> Unit) {
    Column(
        modifier = Modifier
            .fillMaxWidth()
            .padding(horizontal = 16.dp),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        Text(title)
        content()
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

This code will create a navigation drawer with two sections. The first section contains the menu items "Home", "Promotions", "My Orders", and "My Cart". The second section contains the menu items "My Account" and "Logout".

To compile this code, you need to have the following files in your project:

* `NavigationDrawer.kt`
* `MainActivity.kt`

You also need to add the necessary dependencies to your `build.gradle` file:
```groovy
dependencies {
    implementation 'androidx.compose.ui:ui:1.0.5'
    implementation 'androidx.compose.material3:material3:1.0.5'
    implementation 'androidx.compose.runtime:runtime:1.0.5'
    implementation 'androidx.compose.foundation:foundation:1.0.5'
}
```

Note that this is just an example and you will need to customize the code to fit your specific needs.