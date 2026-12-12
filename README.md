## 1. Room Reservation System - Small Boutique Hotel
* **Business:** `[Room Reservation System for a Boutique Hotel]`

## 2. Members and Section
* **Section:** `[BSIT 2A]`
* **Member 1:** `[Semontiza, Wilfredo III F.]` 
* **Member 2:** `[Cabahug, Mave A.]`

## 3. Menu Options and Workflow
* **Main Menu:**
  * `[1]` View rooms
  * `[2]` Reserve room
  * `[0]` Exit
  
* **Workflow:**
  1. Load sample `StandardRoom` and `DeluxeRoom` objects into the `Room[]` array.
  2. Display the main menu and read the user's choice (`1`, `2`, or `0`).
  3. If `1` is chosen, display each room's number, type, capacity, rate per night (`PHP`), and availability status (`Vacant` or `Reserved` with guest name).
  4. If `2` is chosen, prompt for a valid, vacant room number (re-prompting if invalid or already reserved), enter guest name, validate and loop guest count against room capacity, validate and loop nights (`>= 1`), mark the room as reserved via `Reservable`, and print the reservation summary.
  5. If `0` is chosen, exit the loop and display a goodbye message.

## 4. Class Plan
* **Abstract / Parent Class:** `Room` (`Room.java`) — holds shared room fields, status/guest state, `displayInfo()`, abstract `computeCost(int nights)`, and default `getExtras(int nights)` / `getExtrasLabel()` methods.
* **Subclasses:** `StandardRoom` (`StandardRoom.java`) and `DeluxeRoom` (`DeluxeRoom.java`) — extend `Room` and override cost calculation (with `DeluxeRoom` adding `PHP 250.00` per night for breakfast).
* **Interface(s):** `Reservable` (`Reservable.java`) — declares `reserve(String guestName)` and `checkOut()`.
* **Main / Application Class:** `ReservationApp` (`ReservationApp.java`) — manages the `Scanner`, `Room[]` list, console menu loop, input validation loops, room booking, and summary output.

## 5. Task & Code Ownership
* **[Member 1 - Semontiza, Wilfredo III F.]:**
  * **Classes:** `Reservable`, `ReservationApp`
  * **Methods / Features:** `reserve(String guestName)`, `checkOut()`, `main`, `loadRooms`, `viewRooms`, `reserveRoom` (including loop re-prompts for room number, guests, and nights), `printSummary`, `findRoom`, `readInt`
* **[Member 2 - Cabahug, Mave A.]:**
  * **Classes:** `Room`, `StandardRoom`, `DeluxeRoom`
  * **Methods / Features:** `Room` constructor, `computeCost`, `getExtras`, `getExtrasLabel`, `reserve`, `checkOut`, `isReserved`, `displayInfo`, getters, and `StandardRoom` / `DeluxeRoom` cost & breakfast extra implementations