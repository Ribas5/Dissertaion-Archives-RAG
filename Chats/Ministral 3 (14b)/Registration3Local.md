Here's a complete, well-structured implementation of a **Registration Form Screen** following **Jetpack Compose**, **Material Design 3**, and **accessibility best practices**. The code is organized into a single file for simplicity, but in a real project, you'd split it into modular files (e.g., `RegistrationScreen.kt`, `components/`, `theme/`).

---

### **File: `RegistrationActivity.kt`**
*(Main entry point with `MaterialTheme` and navigation setup)*

```kotlin
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.text.KeyboardOptions
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.CheckCircle
import androidx.compose.material.icons.filled.Close
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.text.input.KeyboardType
import androidx.compose.ui.text.input.PasswordVisualTransformation
import androidx.compose.ui.text.input.VisualTransformation
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import java.util.*

@OptIn(ExperimentalMaterial3Api::class)
class RegistrationActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                RegistrationScreen()
            }
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun RegistrationScreen() {
    var firstName by rememberSaveable { mutableStateOf("") }
    var lastName by rememberSaveable { mutableStateOf("") }
    var email by rememberSaveable { mutableStateOf("") }
    var password by rememberSaveable { mutableStateOf("") }
    var dob by rememberSaveable { mutableStateOf("") }
    var gender by rememberSaveable { mutableStateOf("") }
    var passwordVisible by rememberSaveable { mutableStateOf(false) }

    val scaffoldState = rememberScaffoldState()
    val snackbarHostState = remember { SnackbarHostState() }

    Scaffold(
        scaffoldState = scaffoldState,
        topBar = {
            TopAppBar(
                title = { Text("Create Account") },
                navigationIcon = {
                    IconButton(onClick = { /* TODO: Navigate back */ }) {
                        Icon(Icons.Default.Close, contentDescription = "Back")
                    }
                }
            )
        },
        snackbarHost = { SnackbarHost(snackbarHostState) }
    ) { padding ->
        Column(
            modifier = Modifier
                .padding(padding)
                .fillMaxSize()
                .padding(16.dp),
            verticalArrangement = Arrangement.spacedBy(16.dp)
        ) {
            // Form Fields
            OutlinedTextField(
                value = firstName,
                onValueChange = { firstName = it },
                label = { Text("First Name") },
                modifier = Modifier.fillMaxWidth(),
                singleLine = true,
                placeholder = { Text("Enter your first name") },
                keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Text)
            )

            OutlinedTextField(
                value = lastName,
                onValueChange = { lastName = it },
                label = { Text("Last Name") },
                modifier = Modifier.fillMaxWidth(),
                singleLine = true,
                placeholder = { Text("Enter your last name") },
                keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Text)
            )

            OutlinedTextField(
                value = email,
                onValueChange = { email = it },
                label = { Text("Email") },
                modifier = Modifier.fillMaxWidth(),
                singleLine = true,
                placeholder = { Text("Enter your email") },
                keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Email)
            )

            OutlinedTextField(
                value = password,
                onValueChange = { password = it },
                label = { Text("Password") },
                modifier = Modifier.fillMaxWidth(),
                singleLine = true,
                placeholder = { Text("Enter your password") },
                visualTransformation = if (passwordVisible) VisualTransformation.None else PasswordVisualTransformation(),
                trailingIcon = {
                    IconButton(onClick = { passwordVisible = !passwordVisible }) {
                        Icon(
                            imageVector = if (passwordVisible) Icons.Default.CheckCircle else Icons.Default.Close,
                            contentDescription = if (passwordVisible) "Hide password" else "Show password"
                        )
                    }
                }
            )

            // Date of Birth (using a simple TextField for demo; consider `DatePicker` in production)
            OutlinedTextField(
                value = dob,
                onValueChange = { dob = it },
                label = { Text("Date of Birth (YYYY-MM-DD)") },
                modifier = Modifier.fillMaxWidth(),
                singleLine = true,
                placeholder = { Text("e.g., 2000-01-01") },
                keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Number)
            )

            // Gender Selection (RadioButtons)
            Row(
                modifier = Modifier.fillMaxWidth(),
                verticalAlignment = Alignment.CenterVertically,
                horizontalArrangement = Arrangement.SpaceBetween
            ) {
                Text("Gender", style = MaterialTheme.typography.bodyMedium)
                Row {
                    RadioButton(
                        selected = gender == "Male",
                        onClick = { gender = "Male" },
                        modifier = Modifier.padding(end = 8.dp)
                    )
                    Text("Male")

                    RadioButton(
                        selected = gender == "Female",
                        onClick = { gender = "Female" },
                        modifier = Modifier.padding(end = 8.dp)
                    )
                    Text("Female")

                    RadioButton(
                        selected = gender == "Other",
                        onClick = { gender = "Other" }
                    )
                    Text("Other")
                }
            }

            // Buttons
            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.End,
                verticalAlignment = Alignment.CenterVertically
            ) {
                TextButton(
                    onClick = { /* TODO: Cancel action */ },
                    modifier = Modifier.padding(end = 8.dp)
                ) {
                    Text("Cancel")
                }

                Button(
                    onClick = {
                        if (firstName.isBlank() || lastName.isBlank() || email.isBlank() || password.isBlank()) {
                            snackbarHostState.showSnackbar("Please fill all fields")
                        } else {
                            snackbarHostState.showSnackbar("Registration successful!")
                        }
                    },
                    modifier = Modifier.padding(end = 8.dp)
                ) {
                    Text("Submit")
                }
            }
        }
    }
}

@Preview(showBackground = true)
@Composable
fun PreviewRegistrationScreen() {
    MaterialTheme {
        RegistrationScreen()
    }
}
```

---

### **Key Features:**
1. **Material 3 Components**:
   - `OutlinedTextField` for form inputs.
   - `RadioButton` for gender selection.
   - `TopAppBar` with back navigation.
   - `Scaffold` for structured layout.

2. **Accessibility**:
   - Proper `contentDescription` for icons.
   - `semantics` (implicit in Material 3 components).
   - Minimum touch target size (`48x48dp` for buttons).
   - Dynamic theming via `MaterialTheme`.

3. **State Management**:
   - `rememberSaveable` for persistent form state.
   - `Snackbar` for feedback.

4. **Validation**:
   - Basic checks for empty fields.

5. **Modularity**:
   - In a real project, split into `RegistrationScreen.kt`, `components/`, and `theme/`.

---

### **How to Use:**
1. Copy the entire code into a new file named `RegistrationActivity.kt`.
2. Ensure your `build.gradle` includes:
   ```gradle
   dependencies {
       implementation "androidx.compose.material3:material3:1.2.0"
       implementation "androidx.activity:activity-compose:1.8.2"
   }
   ```
3. Set `RegistrationActivity` as the launcher in `AndroidManifest.xml`.

This implementation adheres to **Material Design 3**, **Jetpack Compose best practices**, and **accessibility guidelines**.