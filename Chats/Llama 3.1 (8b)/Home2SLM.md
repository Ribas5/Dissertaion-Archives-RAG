Here is the complete code for the home screen of a banking Android application using Jetpack Compose with Material 3:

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
    val snackbarHostState = remember { SnackbarHostState() }
    val scope = rememberCoroutineScope()

    Scaffold(
        topAppBar = {
            TopAppBar(
                title = {
                    Text("Banking App", style = MaterialTheme.typography.titleLarge)
                },
                actions = {
                    IconButton(onClick = {}) {
                        Icon(Icons.Filled.AccountBalanceWallet, contentDescription = "Account Balance")
                    }
                }
            )
        },
        snackbarHost = { SnackbarHost(snackbarHostState) },
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp)
    ) { paddingValues ->
        Column(
            modifier = Modifier
                .fillMaxWidth()
                .padding(paddingValues),
            verticalArrangement = Arrangement.SpaceEvenly,
            horizontalAlignment = Alignment.CenterHorizontally
        ) {
            Text("Account Balance: R$ 10,000.00", style = MaterialTheme.typography.titleMedium)
            Spacer(modifier = Modifier.height(16.dp))
            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.SpaceEvenly,
                verticalAlignment = Alignment.CenterVertically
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
            Spacer(modifier = Modifier.height(16.dp))
            Text(
                "Recent Transactions",
                style = MaterialTheme.typography.titleMedium,
                modifier = Modifier.padding(start = 16.dp, end = 16.dp)
            )
            LazyColumn(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(horizontal = 16.dp),
                verticalArrangement = Arrangement.spacedBy(8.dp)
            ) {
                items(5) { index ->
                    TransactionItem(index = index)
                }
            }
            Spacer(modifier = Modifier.height(16.dp))
            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.SpaceEvenly,
                verticalAlignment = Alignment.CenterVertically
            ) {
                Button(onClick = {}) {
                    Text("Search")
                }
                IconButton(onClick = {}) {
                    Icon(Icons.Filled.AccountBalanceWallet, contentDescription = "Account Balance")
                }
            }
        }
    }

    @Composable
    fun TransactionItem(index: Int) {
        Card(
            modifier = Modifier
                .fillMaxWidth()
                .padding(horizontal = 16.dp),
            elevation = CardDefaults.elevatedCardElevation(),
            border = BorderDefaults.OutlinedBorder(color = MaterialTheme.colorScheme.outline)
        ) {
            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.SpaceBetween,
                verticalAlignment = Alignment.CenterVertically
            ) {
                Text("Transaction $index", style = MaterialTheme.typography.bodyMedium)
                Text("R$ 100.00", style = MaterialTheme.typography.bodyMedium)
            }
        }
    }
}

@Preview(showBackground = true)
@Composable
fun PreviewHomeScreen() {
    HomeScreen()
}
```

This code creates a home screen with the following features:

*   A top app bar with an account balance icon and title.
*   A section displaying the account balance.
*   A row of buttons for common features like transfer, pix, payment, cards, investments, and loans.
*   A section for recent transactions or account statement using a lazy column.
*   A profile access button and a search button at the bottom.

The code follows Material Design guidelines and includes accessibility features like content descriptions for screen readers. The `TransactionItem` composable function is used to create individual transaction items in the lazy column.

To compile this code, you will need to include the necessary dependencies in your `build.gradle` file:

```groovy
dependencies {
    implementation 'androidx.compose.ui:ui:1.2.0'
    implementation 'androidx.compose.material3:material3:1.2.0-alpha02'
    implementation 'androidx.compose.runtime:runtime:1.2.0'
    implementation 'androidx.compose.ui:ui-tooling:1.2.0'
}
```

Make sure to replace the version numbers with the latest available versions.

You can run this code in an Android Studio project by creating a new Compose activity and pasting the code into it.