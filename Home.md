# Project Car Maintenance: Final Project Outline

**Alexander Carvajal**  
COM-437 — Android Programming for Beginners  
December 13, 2026  
Documentation version 0.4 | App version 1.0.0

**Status:** App built and APK compiled. Physical-device verification remains.

## I. Project description

### A. Purpose
Project Car Maintenance is an Android app for owners of older vehicles to organize repairs, maintenance history, and parts information. Working on older cars often involves tracking discontinued parts and remembering completed work.

### B. Intended users and scope
The initial audience is individual owners who maintain or restore their own vehicles. Version 1.0 provides a local vehicle, maintenance, and parts log. Supplier searches, cloud backup, and automated compatibility matching remain future work.

### C. Current status
The project includes an MIT App Inventor implementation, editable Designer and Blocks files, an AIA project, and a signed classroom APK. The blocks passed MIT editor and YAIL-generation checks. Fourteen logic-simulation tests passed, and an initial build installed and launched on an Android 6 emulator. Physical-device checks remain open. Compilation and launch do not prove that every feature works on every phone.

## II. Problem addressed

### A. Scattered repair information
Owners may keep receipts, part numbers, and repair notes in different places. This makes it difficult to review service history or find a supplier while working on a car. The app associates records with the correct vehicle.

### B. Example use
Before visiting a salvage yard, an owner can review a saved parts entry containing a part number, supplier notes, and possible donor vehicle. Compatibility information remains a user-entered research note; owners must verify fitment before purchasing or installing parts.

### C. Success criteria
The app includes saving, retrieval, vehicle filtering, and confirmed deletion. Logic-simulation tests cover persistence and separation between vehicles. Saving and reopening records require an end-to-end check on a physical Android phone.

## III. Platform

### A. Target environment
The app targets Android using MIT App Inventor. Its interface supports touch entry and uses TinyDB for local saved records. An initial APK installed and launched on an Android 6 / API 23 emulator. Broader compatibility requires testing on a current Android phone.

### B. Development tool decision
The M5 outline considered Android Studio. MIT App Inventor was selected because the supplied course activities and final rubric refer to its Designer, Blocks Editor, Canvas, arrangements, sound, and sensors. The delivered AIA contains actual editable blocks.

## IV. Front-end and back-end support

### A. Front end
One Android screen contains three panels: Garage, Add record, and History. Labeled controls support vehicle selection, record entry, saving, cancellation, and confirmed deletion. Validation messages explain missing or invalid values.

### B. Local data and application logic
Each vehicle uses a unique user-entered label rather than a separate VIN or vehicle-ID database. Records store that label and an entry ID. TinyDB stores vehicles, records, and the selected vehicle locally, without a cloud server or account. TinyDB provides persistent on-device storage in App Inventor (Massachusetts Institute of Technology, n.d.-b). Vehicle renaming and cloud synchronization are outside version 1.0.

### C. Services and privacy
Location capture starts only when requested and stops after a fix, timeout, navigation, cancellation, or permission error. Continuous tracking is not required. Records and private photo copies remain on the phone. Uninstalling clears local data; backup/export remains future work.

## V. Functionality

### A. Vehicle records
Users add a vehicle label, such as year, make, and model, and select it from a picker. Blank and exact duplicate labels are rejected. Mileage belongs to each maintenance or parts entry.

### B. Maintenance and parts
Users save an entry type, date, whole-mile mileage, description, nonnegative USD cost, and optional notes. Notes can hold supplier information and part numbers. Saved history is filtered by vehicle. Users can select a record to view details or delete it after confirmation. Record editing remains future work.

### C. Events, arguments, and variables
Actual event blocks validate and save entries. Global variables track vehicles, records, selected vehicle, totals, form date, and attachments. Parameterized procedures include SwitchView(view) and ShowDetail(entry). LocationChanged consumes latitude and longitude; the confirmation event consumes the user's choice.

### D. Required UI components
| Rubric category | Implementation |
| --- | --- |
| Buttons | Vehicle entry, navigation, saving, cancellation, deletion, and location capture |
| Images | Original car artwork, icon, photo picker, and saved detail image |
| Canvas | Maintenance and parts spending bars drawn from saved data |
| Sound | Original optional save sound controlled by a checkbox |
| Arrangements | Horizontal navigation and vertical content panels |
| Sensors | LocationSensor with parameterized event and timeout |

These components are implemented. Physical photo access, audible playback, and a GPS fix remain unverified.

## VI. Design and wireframes

### A. Screen sequence
Users add or select a vehicle in Garage, enter a maintenance or parts record, and view that vehicle's History. Saving opens History. Cancel leaves saved records unchanged.

### B. Visual approach
Readable labels, consistent spacing, and grouped controls support touch use. Costs and mileage have explicit units. Text confirmation accompanies saves so sound is not the only feedback.

### C. Original wireframes
The following original illustrations show the earlier design with sample data. They are design diagrams, not screenshots of the implemented app.

![Original design wireframes](https://raw.githubusercontent.com/Mitsu3K/Project-Car-Maintenance/main/docs/wireframes.svg)

[View wireframes](https://github.com/Mitsu3K/Project-Car-Maintenance/blob/main/docs/wireframes.svg) | [Initial emulator screenshot](https://github.com/Mitsu3K/Project-Car-Maintenance/blob/main/docs/app-garage-empty.png) | [Blocks overview](https://github.com/Mitsu3K/Project-Car-Maintenance/blob/main/docs/blocks-overview.png)

## VII. Version changelog and progress

### A. Previous documentation, version 0.1
The initial repository established the project name and car maintenance concept.

### B. M5 documentation, version 0.2
The M5 update expanded the proposed vehicle, maintenance, and parts scope. It added screen designs, local-storage considerations, validation requirements, and a changelog. App features were planned at that stage.

### C. Previous documentation, version 0.3
The formal outline added the problem statement, platform decision, front-end and back-end support, original wireframes, and reflection. This was documentation progress before implementation.

### D. Current app, version 1.0.0; documentation, version 0.4
Version 1.0.0 implements vehicle and record entry, validation, filtered history, spending totals, confirmed deletion, local persistence, and optional attachments. The APK compiles and its signatures verify. Documentation 0.4 records implementation and verification limits and publishes this Wiki outline.

### E. Future updates
Physical-device verification is next. Later versions may add editing, backup/export, and usability improvements based on feedback. Supplier catalogs and compatibility matching require additional research.

## VIII. Verification and portfolio publication

### A. Verification evidence
Completed checks include MIT block loading, YAIL generation, APK compilation, and APK signature verification. The source contains 53 components and 584 blocks across 43 top-level stacks. Fourteen tests execute the actual block structure with simulated components. An initial Android emulator build installed and launched. The final source corrects Canvas text alignment observed in that smoke test. A final save-and-reopen test, photo attachment, audible sound, and GPS fix require a physical device.

[Testing evidence and remaining checklist](https://github.com/Mitsu3K/Project-Car-Maintenance/blob/main/docs/TESTING.md)

### B. Repository and Wiki
The README provides a project overview; this Wiki publishes the formal outline. GitHub distinguishes README overviews from longer Wiki documentation (GitHub, n.d.). The M5 outline remains a historical documentation stage. Whether this repository meets any instructor-assigned GitHub Classroom destination still requires confirmation.

### C. Portfolio files
The repository includes the app name, reflection, editable AIA, signed APK, source ZIP, formal report, and APK download QR code. A nine-slide pitch presentation accompanies the project. Physical-device checks, Classroom destination confirmation, and course submission remain outstanding.

### D. Links
- [Repository](https://github.com/Mitsu3K/Project-Car-Maintenance)
- [README](https://github.com/Mitsu3K/Project-Car-Maintenance/blob/main/README.md)
- [Download APK](https://raw.githubusercontent.com/Mitsu3K/Project-Car-Maintenance/main/releases/ProjectCarMaintenance.apk)
- [Editable AIA](https://raw.githubusercontent.com/Mitsu3K/Project-Car-Maintenance/main/releases/ProjectCarMaintenance.aia)
- [Source ZIP, formal report, and QR code](https://github.com/Mitsu3K/Project-Car-Maintenance/tree/main/releases)
- [Pitch presentation](https://chatgpt.com/space/page_3c516a8bf3188191b8809a326486f796)
- [M5 outline](https://github.com/Mitsu3K/Project-Car-Maintenance/blob/main/docs/M5-Project-Outline.md)

## IX. Reflection and proposed next step

### A. Reflection
Planning this project connected a problem with older vehicles to the screens and data an app needs. The M5 outline helped narrow the scope. Implementation required explicit decisions about vehicle ownership of records, invalid entries, and stopping a sensor. The work also showed the difference between documenting a feature, compiling an app, and demonstrating that it works on a phone.

### B. Next step
Test the APK on a physical phone and complete the open verification checklist. Then ask owners to try saving and finding records before adding features. Claims about demand, time saved, or willingness to pay require feedback from that pilot.

## References

Massachusetts Institute of Technology. (n.d.-a). *MIT App Inventor*. https://appinventor.mit.edu/

Massachusetts Institute of Technology. (n.d.-b). *Storage: TinyDB*. https://ai2.appinventor.mit.edu/reference/components/storage.html#TinyDB

Massachusetts Institute of Technology. (n.d.-c). *Sensors: LocationSensor*. https://ai2.appinventor.mit.edu/reference/components/sensors.html#LocationSensor

GitHub. (n.d.). *About wikis*. https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis
