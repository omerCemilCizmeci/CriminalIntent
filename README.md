# CriminalIntent

An Android app for keeping track of office "crimes" (small workplace mishaps). Users browse a list of crimes, open one to see its details, edit its title and date, and mark it as solved. Based on the CriminalIntent app from *Android Programming: The Big Nerd Ranch Guide*.

## Features

- **Crime list:** scrollable list of crimes built with RecyclerView
- **Crime details:** edit the title and mark a crime as solved with a checkbox
- **Date picker:** change a crime's date in a dialog (DialogFragment)
- **Swipe navigation:** swipe left and right between crimes with ViewPager
- **Sample data:** the app starts with 100 generated crimes, with every other one marked as solved

## Tech Stack

- Java 11
- Android SDK (min SDK 24, target SDK 36)
- Fragments (single-fragment activity pattern)
- RecyclerView, ViewPager, DialogFragment
- Material Components, ConstraintLayout
- Gradle (Kotlin DSL)

## Project Structure

```
app/src/main/java/com/example/criminalintent/
├── Crime.java                  # Crime model (id, title, date, solved)
├── CrimeLab.java               # Singleton that holds the list of crimes
├── SingleFragmentActivity.java # Base activity that hosts one fragment
├── CrimeListActivity.java      # Hosts the crime list
├── CrimeListFragment.java      # RecyclerView list of crimes
├── CrimePagerActivity.java     # Swipe between crime details (ViewPager)
├── CrimeFragment.java          # Details and editing for a single crime
├── DatePickerFragment.java     # Date picker dialog
└── MainActivity.java
```

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/omerCemilCizmeci/CriminalIntent.git
   ```
2. Open the project in Android Studio.
3. Let Gradle sync, then run the app on an emulator or a device (Android 7.0+).

## Note

This is a course project. Crimes are kept in memory only, so changes are lost when the app is closed.
