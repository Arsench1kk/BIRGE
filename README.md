# BIRGE · Early UIKit prototype

This Swift prototype explores a shared ride from two perspectives. A driver creates a ride and sets the number of seats. A passenger browses the available rides. The app stores demo records locally with Core Data.

[Current iOS apps and scheduling research](https://github.com/Arsench1kk/birge-ios) · [Architecture decisions](https://github.com/Arsench1kk/birge-architecture)

## Follow a ride through the code

1. [CreateRideViewController](BIRGE_demo001/ViewControllers/CreateRideViewController.swift) reads the form and calls `createRide` when the driver submits it.
2. [CoreDataManager](BIRGE_demo001/Managers/CoreDataManager.swift) manages the local [data model](BIRGE_demo001/Models) and saves the context.
3. [AvailableRidesViewController](BIRGE_demo001/ViewControllers/AvailableRidesViewController.swift) calls `getAvailableRides()` to load the passenger list.

[AppDelegate](AppDelegate.swift) preloads demo data. Use synthetic details when exploring the [local account flow](BIRGE_demo001/Services/AuthService.swift).
