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
        bottomBar = {
            BottomAppBar(
                cutoutShape = CutoutShape.roundedCorner,
                backgroundColor = MaterialTheme.colorScheme.background
            ) {
                Text("Bottom Bar")
            }
        }
    ) { paddingValues ->
        Drawer(
            drawerState = drawerState,
            onDrawerStateChanged = { state -> },
            scope = scope,
            contentPadding = PaddingValues(horizontal = 16.dp, vertical = 8.dp)
        ) {
            NavigationMenu()
        }

        // Content
        Column(
            modifier = Modifier.padding(paddingValues),
            horizontalArrangement = Arrangement.Center,
            verticalArrangement = Arrangement.Center
        ) {
            Text("Content")
        }
    }
}

@Composable
fun NavigationMenu() {
    val scope = rememberCoroutineScope()
    var expanded by remember { mutableStateOf(false) }

    Column(
        modifier = Modifier
            .fillMaxWidth()
            .padding(16.dp),
        horizontalArrangement = Arrangement.Start,
        verticalArrangement = Arrangement.Center
    ) {
        Text(
            text = "Menu",
            style = MaterialTheme.typography.titleLarge,
            color = MaterialTheme.colorScheme.onBackground
        )

        Divider(
            modifier = Modifier.padding(top = 16.dp),
            color = MaterialTheme.colorScheme.background
        )

        NavigationMenuItem(
            title = "Home",
            icon = Icons.Filled.Home,
            onClick = { scope.launch { expanded = false } }
        )
        NavigationMenuItem(
            title = "Promotions",
            icon = Icons.Filled.Star,
            onClick = { scope.launch { expanded = false } }
        )
        NavigationMenuItem(
            title = "My Orders",
            icon = Icons.Filled.ShoppingCart,
            onClick = { scope.launch { expanded = false } }
        )
        NavigationMenuItem(
            title = "My Cart",
            icon = Icons.Filled.ShoppingCart,
            onClick = { scope.launch { expanded = false } }
        )

        Divider(
            modifier = Modifier.padding(top = 16.dp),
            color = MaterialTheme.colorScheme.background
        )

        Text(
            text = "Account",
            style = MaterialTheme.typography.titleLarge,
            color = MaterialTheme.colorScheme.onBackground
        )
        NavigationMenuItem(
            title = "My Account",
            icon = Icons.Filled.Person,
            onClick = { scope.launch { expanded = false } }
        )
        NavigationMenuItem(
            title = "Logout",
            icon = Icons.Filled.Logout,
            onClick = { scope.launch { expanded = false } }
        )
    }
}

@Composable
fun NavigationMenuItem(title: String, icon: ImageVector, onClick: () -> Unit) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .clickable(onClick = onClick),
        horizontalArrangement = Arrangement.Start,
        verticalAlignment = Alignment.CenterVertically
    ) {
        Icon(imageVector = icon, contentDescription = title)
        Text(text = title, style = MaterialTheme.typography.bodyMedium)
    }
}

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
    implementation 'androidx.compose.ui:ui:1.2.0'
    implementation 'androidx.compose.material3:material3:1.2.0'
    implementation 'androidx.compose.runtime:runtime:1.2.0'
}
```
Note that this is just an example code and you may need to modify it to fit your specific requirements.