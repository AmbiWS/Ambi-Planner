# Ambi Planner

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![Dagger 2](https://img.shields.io/badge/Dagger%202-2C8EBB?style=flat-square&logo=google&logoColor=white)
![Room](https://img.shields.io/badge/Room-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Coroutines](https://img.shields.io/badge/Coroutines-7F52FF?style=flat-square&logo=kotlin&logoColor=white)

### About

A daily routine planner for Android. Create routines with a start time and duration,
get reminded on time, check them off during the day and see how each day went on a calendar.

* Routines with a title, description, start time and time to complete — create, edit and delete
* Reminder notifications at the start time, scheduled with exact alarms
* Tapping a reminder marks the routine as done
* Automatic reset at midnight; alarms are restored after a reboot, time or time zone change
* Every day is rated as *all done*, *partly done* or *nothing done*; days when the app was not opened are filled in automatically
* Calendar screen with the result of each day and overall statistics

### Tech

* **Kotlin 2.3**, minSdk 26, targetSdk 36
* **MVVM + Clean Architecture**: data / domain / ui layers, interactors and mappers
* **Dagger 2** on KSP: custom scopes, ViewModel multibinding
* **Room** with Coroutines and Flow, LiveData
* **Jetpack Navigation** driven by ViewModel commands, custom bottom navigation
* **AlarmManager**, broadcast receivers and notification channels
* **AdapterDelegates** for lists, [Kizitonwose Calendar](https://github.com/kizitonwose/Calendar) for the calendar view
* Prepared network layer: Retrofit + OkHttp with a custom error-handling call adapter
