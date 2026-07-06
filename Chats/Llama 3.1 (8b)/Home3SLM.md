Here is the complete code for a home screen for a banking Android application using Jetpack Compose with Material 3:

```kotlin
import androidx.compose.foundation.layout.*
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.AccountBalanceWallet
import androidx.compose.material.icons.filled.ArrowBack
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun HomeScreen() {
    Scaffold(
        topAppBar = {
            TopAppBar(
                title = { Text("Home") },
                navigationIcon = {
                    IconButton(onClick = {}) {
                        Icon(Icons.Filled.ArrowBack, contentDescription = "Go back")
                    }
                }
            )
        },
        snackbarHost = { SnackbarHost(snackbarHostState) }
    ) { paddingValues ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(paddingValues),
            verticalArrangement = Arrangement.SpaceEvenly,
            horizontalAlignment = Alignment.CenterHorizontally
        ) {
            // Account Balance Section
            Card(
                modifier = Modifier.padding(16.dp),
                elevation = 8.dp
            ) {
                Column(
                    modifier = Modifier.padding(16.dp),
                    verticalArrangement = Arrangement.SpaceBetween
                ) {
                    Text(
                        text = "Account Balance",
                        style = MaterialTheme.typography.titleLarge,
                        fontWeight = FontWeight.Bold
                    )
                    Text(
                        text = "\$10,000.00",
                        style = MaterialTheme.typography.headlineMedium,
                        fontSize = 24.sp
                    )
                }
            }

            // Shortcuts Section
            Card(
                modifier = Modifier.padding(16.dp),
                elevation = 8.dp
            ) {
                Column(
                    modifier = Modifier.padding(16.dp),
                    verticalArrangement = Arrangement.SpaceEvenly
                ) {
                    Button(onClick = {}) {
                        Text("Transfer")
                    }
                    Button(onClick = {}) {
                        Text("Pix")
                    }
                    Button(onClick = {}) {
                        Text("Payment")
                    }
                    Button(onClick = {}) {
                        Text("Cards")
                    }
                    Button(onClick = {}) {
                        Text("Investments")
                    }
                    Button(onClick = {}) {
                        Text("Loans")
                    }
                }
            }

            // Recent Transactions Section
            Card(
                modifier = Modifier.padding(16.dp),
                elevation = 8.dp
            ) {
                Column(
                    modifier = Modifier.padding(16.dp),
                    verticalArrangement = Arrangement.SpaceEvenly
                ) {
                    Text(
                        text = "Recent Transactions",
                        style = MaterialTheme.typography.titleLarge,
                        fontWeight = FontWeight.Bold
                    )
                    // Add recent transactions list here
                }
            }

            // Profile Access Button
            Button(onClick = {}) {
                Text("Profile")
            }

            // Search Button
            Button(onClick = {}) {
                Text("Search")
            }
        }
    }
}

@Composable
fun Greeting(name: String) {
    Text("Hello, $name!")
}

@Preview(showBackground = true)
@Composable
fun PreviewHomeScreen() {
    HomeScreen()
}
```

To compile this code, you will need to create a new Android project in Android Studio and add the following dependencies to your `build.gradle` file:

```groovy
dependencies {
    implementation 'androidx.compose.ui:ui:1.2.0'
    implementation 'androidx.compose.material3:material3:1.2.0-alpha02'
    implementation 'androidx.compose.runtime:runtime:1.2.0'
    implementation 'androidx.compose.ui:ui-tooling:1.2.0'
}
```

You will also need to create a new layout file `activity_main.xml` in the `res/layout` directory with the following content:

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

</androidx.constraintlayout.widget.ConstraintLayout>
```

Finally, you can run the app on an emulator or physical device to see the home screen in action.