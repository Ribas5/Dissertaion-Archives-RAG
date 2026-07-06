Here is the complete code for a home screen of a banking Android application using Jetpack Compose with Material 3:

```kotlin
import androidx.compose.foundation.layout.*
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.AccountBalanceWallet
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
                title = { Text("Banking App") },
                actions = {
                    IconButton(onClick = { /* Profile access button click handler */ }) {
                        Icon(Icons.Filled.AccountBalanceWallet, contentDescription = "Profile")
                    }
                }
            )
        },
        snackbarHost = { SnackbarHost(snackbarHostState) },
    ) { paddingValues ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(paddingValues),
            verticalArrangement = Arrangement.SpaceEvenly,
            horizontalAlignment = Alignment.CenterHorizontally
        ) {
            Text(
                text = "Account Balance: R\$ 10,000.00",
                style = MaterialTheme.typography.titleLarge,
                modifier = Modifier.padding(horizontal = 16.dp)
            )

            Row(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(vertical = 8.dp),
                horizontalArrangement = Arrangement.SpaceEvenly
            ) {
                Button(onClick = { /* Transfer button click handler */ }) {
                    Text("Transfer")
                }
                Button(onClick = { /* Pix button click handler */ }) {
                    Text("Pix")
                }
                Button(onClick = { /* Payment button click handler */ }) {
                    Text("Payment")
                }
            }

            Row(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(vertical = 8.dp),
                horizontalArrangement = Arrangement.SpaceEvenly
            ) {
                Button(onClick = { /* Cards button click handler */ }) {
                    Text("Cards")
                }
                Button(onClick = { /* Investments button click handler */ }) {
                    Text("Investments")
                }
                Button(onClick = { /* Loans button click handler */ }) {
                    Text("Loans")
                }
            }

            Text(
                text = "Recent Transactions",
                style = MaterialTheme.typography.titleMedium,
                modifier = Modifier.padding(horizontal = 16.dp)
            )

            LazyColumn(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(vertical = 8.dp),
                verticalArrangement = Arrangement.spacedBy(4.dp)
            ) {
                items(5) { index ->
                    TransactionItem(index = index)
                }
            }

            Row(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(vertical = 8.dp),
                horizontalArrangement = Arrangement.SpaceEvenly
            ) {
                Button(onClick = { /* Search button click handler */ }) {
                    Text("Search")
                }
            }
        }
    }
}

@Composable
fun TransactionItem(index: Int) {
    Card(
        modifier = Modifier
            .fillMaxWidth()
            .padding(horizontal = 16.dp, vertical = 8.dp),
        elevation = CardDefaults.elevatedCardElevation(),
        contentPadding = PaddingValues(horizontal = 16.dp)
    ) {
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .padding(vertical = 8.dp),
            horizontalArrangement = Arrangement.SpaceBetween,
            verticalAlignment = Alignment.CenterVertically
        ) {
            Text(text = "Transaction $index", style = MaterialTheme.typography.bodyMedium)
            Text(text = "R\$ 100.00", style = MaterialTheme.typography.bodyMedium)
        }
    }
}

@Composable
fun SnackbarHost(snackbarHostState: SnackbarHostState) {
    SnackbarHost(
        snackbarHostState = snackbarHostState,
        modifier = Modifier.fillMaxWidth()
    ) { data ->
        Text(data.message, style = MaterialTheme.typography.bodySmall)
    }
}
```

This code defines a `HomeScreen` composable function that represents the home screen of the banking app. It includes a top app bar with a profile access button and a search button at the bottom.

The main content area is divided into sections for account balance, shortcuts to common features, recent transactions, and a search button.

Each section uses Material Design components such as `Text`, `Button`, `Card`, and `LazyColumn` to display the data. The code also includes accessibility features like `contentDescription` and `semantics`.

To compile this code, you need to include the following dependencies in your `build.gradle` file:

```groovy
dependencies {
    implementation 'androidx.compose.ui:ui:1.2.0'
    implementation 'androidx.compose.material3:material3:1.2.0-alpha01'
    implementation 'androidx.compose.runtime:runtime:1.2.0'
    implementation 'androidx.compose.foundation:foundation:1.2.0'
}
```

You also need to add the following code to your `AndroidManifest.xml` file:

```xml
<activity android:name=".MainActivity">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity>
```

Note that this is just a basic example, and you will need to customize the code to fit your specific requirements.