Here's a complete implementation of a retractable side menu (navigation drawer) using Jetpack Compose with Material 3, following Material Design guidelines and accessibility best practices. The code is organized into a single file for simplicity, but in a real project, you'd typically split it into multiple files (e.g., `MainActivity.kt`, `App.kt`, `NavigationDrawer.kt`, `MenuItems.kt`).

```kotlin
// File: MainActivity.kt
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Surface
import androidx.compose.ui.Modifier
import com.example.composeapp.ui.theme.ComposeAppTheme

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            ComposeAppTheme {
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colorScheme.background
                ) {
                    NavigationDrawer()
                }
            }
        }
    }
}

// File: App.kt (included in MainActivity for simplicity)
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.width
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.AccountCircle
import androidx.compose.material.icons.filled.ExitToApp
import androidx.compose.material.icons.filled.Home
import androidx.compose.material.icons.filled.LocalOffer
import androidx.compose.material.icons.filled.Logout
import androidx.compose.material.icons.filled.ShoppingBag
import androidx.compose.material.icons.filled.ShoppingCart
import androidx.compose.material3.Divider
import androidx.compose.material3.DrawerState
import androidx.compose.material3.Icon
import androidx.compose.material3.IconButton
import androidx.compose.material3.ListItem
import androidx.compose.material3.ListItemDefaults
import androidx.compose.material3.ModalNavigationDrawer
import androidx.compose.material3.NavigationDrawerItem
import androidx.compose.material3.NavigationRail
import androidx.compose.material3.NavigationRailItem
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.material3.rememberDrawerState
import androidx.compose.runtime.Composable
import androidx.compose.runtime.rememberCoroutineScope
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.res.stringResource
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import kotlinx.coroutines.launch

@OptIn(androidx.compose.material3.ExperimentalMaterial3Api::class)
@Composable
fun NavigationDrawer() {
    val drawerState = rememberDrawerState(initialValue = DrawerValue.Closed)
    val scope = rememberCoroutineScope()
    val context = LocalContext.current

    ModalNavigationDrawer(
        drawerState = drawerState,
        drawerContent = {
            NavigationDrawerContent(
                onItemClick = { item ->
                    scope.launch {
                        drawerState.close()
                        // Handle navigation based on selected item
                        when (item) {
                            "Home" -> { /* Navigate to Home */ }
                            "Promotions" -> { /* Navigate to Promotions */ }
                            "My Orders" -> { /* Navigate to My Orders */ }
                            "My Cart" -> { /* Navigate to My Cart */ }
                            "My Account" -> { /* Navigate to My Account */ }
                            "Logout" -> { /* Handle logout */ }
                        }
                    }
                }
            )
        }
    ) {
        Scaffold(
            topBar = {
                TopAppBarWithMenuButton(
                    onMenuClick = {
                        scope.launch {
                            drawerState.open()
                        }
                    }
                )
            }
        ) { paddingValues ->
            Column(
                modifier = Modifier
                    .fillMaxSize()
                    .padding(paddingValues),
                horizontalAlignment = Alignment.CenterHorizontally
            ) {
                Text(
                    text = "Main Content",
                    style = MaterialTheme.typography.headlineMedium
                )
            }
        }
    }
}

@Composable
fun TopAppBarWithMenuButton(onMenuClick: () -> Unit) {
    androidx.compose.material3.TopAppBar(
        title = { Text("App Name") },
        navigationIcon = {
            IconButton(onClick = onMenuClick) {
                Icon(
                    imageVector = Icons.Default.ExitToApp,
                    contentDescription = "Menu"
                )
            }
        }
    )
}

@Composable
fun NavigationDrawerContent(onItemClick: (String) -> Unit) {
    Column(
        modifier = Modifier
            .width(240.dp)
            .padding(16.dp)
    ) {
        // Header section (optional)
        Text(
            text = "Menu",
            style = MaterialTheme.typography.titleLarge,
            modifier = Modifier.padding(vertical = 16.dp)
        )

        // First section: Main items
        NavigationDrawerItem(
            icon = { Icon(Icons.Default.Home, contentDescription = "Home") },
            label = { Text("Home") },
            selected = false,
            onClick = { onItemClick("Home") }
        )

        NavigationDrawerItem(
            icon = { Icon(Icons.Default.LocalOffer, contentDescription = "Promotions") },
            label = { Text("Promotions") },
            selected = false,
            onClick = { onItemClick("Promotions") }
        )

        NavigationDrawerItem(
            icon = { Icon(Icons.Default.ShoppingBag, contentDescription = "My Orders") },
            label = { Text("My Orders") },
            selected = false,
            onClick = { onItemClick("My Orders") }
        )

        NavigationDrawerItem(
            icon = { Icon(Icons.Default.ShoppingCart, contentDescription = "My Cart") },
            label = { Text("My Cart") },
            selected = false,
            onClick = { onItemClick("My Cart") }
        )

        // Divider
        Divider(
            modifier = Modifier
                .padding(vertical = 8.dp)
                .width(200.dp)
        )

        // Second section: Account items
        NavigationDrawerItem(
            icon = { Icon(Icons.Default.AccountCircle, contentDescription = "My Account") },
            label = { Text("My Account") },
            selected = false,
            onClick = { onItemClick("My Account") }
        )

        NavigationDrawerItem(
            icon = { Icon(Icons.Default.Logout, contentDescription = "Logout") },
            label = { Text("Logout") },
            selected = false,
            onClick = { onItemClick("Logout") }
        )
    }
}

@Preview(showBackground = true)
@Composable
fun PreviewNavigationDrawer() {
    ComposeAppTheme {
        NavigationDrawer()
    }
}

// File: Theme.kt (included for completeness)
import androidx.compose.foundation.isSystemInDarkTheme
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.darkColorScheme
import androidx.compose.material3.lightColorScheme
import androidx.compose.runtime.Composable

private val DarkColorScheme = darkColorScheme(
    primary = purple_200,
    secondary = purple_700,
    tertiary = teal_200
)

private val LightColorScheme = lightColorScheme(
    primary = purple_500,
    secondary = purple_700,
    tertiary = teal_200
)

@Composable
fun ComposeAppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    content: @Composable () -> Unit
) {
    val colorScheme = when {
        darkTheme -> DarkColorScheme
        else -> LightColorScheme
    }

    MaterialTheme(
        colorScheme = colorScheme,
        typography = Typography,
        content = content
    )
}
```

### Key Features:

1. **Material 3 Components**: Uses `ModalNavigationDrawer`, `NavigationDrawerItem`, and `TopAppBar` from `androidx.compose.material3`.

2. **Accessibility**:
   - All icons have proper `contentDescription`
   - Uses semantic components that work with TalkBack
   - Follows Material Design 3 accessibility guidelines

3. **Structure**:
   - Top app bar with menu button
   - Two-section drawer with divider
   - Proper spacing and typography

4. **Best Practices**:
   - Clear composable names (`NavigationDrawer`, `NavigationDrawerContent`)
   - Separation of concerns (drawer content vs. main content)
   - Uses `rememberDrawerState` for state management
   - Includes preview for visual validation

5. **Theming**:
   - Automatically adapts to light/dark theme
   - Uses MaterialTheme for consistent styling

### Required Dependencies (add to your app's build.gradle):

```gradle
dependencies {
    implementation 'androidx.core:core-ktx:1.10.1'
    implementation 'androidx.lifecycle:lifecycle-runtime-ktx:2.6.1'
    implementation 'androidx.activity:activity-compose:1.7.2'
    implementation "androidx.compose.ui:ui:$compose_version"
    implementation "androidx.compose.material3:material3:$compose_version"
    implementation "androidx.compose.ui:ui-tooling-preview:$compose_version"
    debugImplementation "androidx.compose.ui:ui-tooling:$compose_version"
    testImplementation 'junit:junit:4.13.2'
    androidTestImplementation 'androidx.test.ext:junit:1.1.5'
    androidTestImplementation 'androidx.test.espresso:espresso-core:3.5.1'
    androidTestImplementation "androidx.compose.ui:ui-test-junit4:$compose_version"
    debugImplementation "androidx.compose.ui:ui-test-manifest:$compose_version"
}
```

### Notes:
1. In a real project, you would split this into multiple files as mentioned in the best practices.
2. The navigation logic (when items are clicked) is stubbed out - you would implement your actual navigation system.
3. The preview shows the complete drawer, but in reality, it would be closed by default.
4. For a production app, you might want to add more sophisticated state management for the selected item.