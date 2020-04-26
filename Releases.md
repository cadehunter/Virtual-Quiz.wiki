This page is a history of previous updates to Virtual Quiz.

### Version 1.0
* Added initial basic support for peer-to-peer communication between devices.

### Version 1.1
#### Build 1
New features:
* Added primitive support for multiple people to quiz on the same device.

#### Build 2
User interface changes:
* Added About screen.
* Redesigned user experience for entering quizzer information, including how to add more quizzers on the same device.

#### Build 3
New features:
* Added the ability for the quizmaster to press the space bar to arm Virtual Quiz.

User interface changes:
* Dark Mode support.

Error management changes:
* Starting with this build, Virtual Quiz checks to make sure you have a valid URL when joining a quiz.

#### Build 4
User interface changes:
* Added custom alert box.
* Added instructions for how to jump when multiple quizzers are using the same device.
* Added hover effects for most buttons.
* Changed styles for disabled buttons.
* Tweaked About screen animation to be more responsive on slower devices.

Technical changes:
* The quizmaster’s device now forwards arm and jump events to quizzer devices, allowing all participants to see who jumped and when the app is armed.

Error management changes:
* Added errors for when the user is using the wrong browser or has Javascript disabled.
* Made error messages more similar between screens.

#### Build 5
New features:
* Added a link on the about screen to report bugs by opening an issue on GitHub.
* Added clock support for questions.
* Added sound effects for when a quizzer jumps or a timer expires.
* The connected quizzers list is now shown to all devices in the round.

User interface changes:
* Changed UI font to Neuzeit Grotesk from Adobe Fonts.
* Revamped UI for displaying the name of a jumped quizzer.
* Redesigned UI for jumping instructions when multiple quizzers are using the same device.
* Made the UI for adding and removing quizzers when joining a round more compact.

Technical changes:
* Moved all JavaScript to a separate file and reorganized variables and functions in the code.
* Added safety checks when validating input to join a round.

Error management changes:
* Moved all error-detecting code to the <head> element for a more fluid user experience.
* Made some error text more clear and comprehensive.