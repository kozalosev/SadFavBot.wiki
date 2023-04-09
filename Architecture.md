Architecture
============
A standard bot architecture with handlers, which are separate implementations for processing incoming messages or requests, is used. Each handler is an implementation of one of the following interfaces:
* [MessageHandler](https://github.com/kozalosev/SadFavBot/blob/42a0ec711d436b5e06396d81c8a09714a2ba3cd3/base/types.go#L11-L14)
* [InlineHandler](https://github.com/kozalosev/SadFavBot/blob/42a0ec711d436b5e06396d81c8a09714a2ba3cd3/base/types.go#L16-L19)
* [CallbackHandler](https://github.com/kozalosev/SadFavBot/blob/42a0ec711d436b5e06396d81c8a09714a2ba3cd3/base/types.go#L21-L24)

They all implement the same concept:

1) by returning `true` from the `CanHandle()` method, the handler indicates that the message is intended for processing by the handler;
2) the processing itself is implemented in the `Handle()` method.

The main goroutine either run a [message receiving loop](https://github.com/kozalosev/SadFavBot/blob/42a0ec711d436b5e06396d81c8a09714a2ba3cd3/main.go#L75-L85) (development/debug mode, convenient for use on a local machine), or start a [server](https://github.com/kozalosev/SadFavBot/blob/main/webhook.go) that accepts requests (web hooks) from Telegram servers (production mode). For each request, a new goroutine is created, which determines a handler, responsible for the given message, and calls its `Handle()` method.

However, unlike bots implemented in interpreted languages like Python, here we need to specify a [list of handlers](https://github.com/kozalosev/SadFavBot/blob/42a0ec711d436b5e06396d81c8a09714a2ba3cd3/main.go#L117-L142) explicitly, which is fixed at compile time and cannot be changed later without rebuilding the application.

Telemetry
---------
Metrics for handlers are also registered and incremented automatically. They're exposed as an HTTP endpoint in a format suitable for scrape by Prometheus. More details can be found in a [[separate document|Metrics]].

Forms and wizards
-----------------
To execute most commands, the bot needs to get a bunch of parameters from the user. This is often impossible to do in one message. Therefore, there is a need for forms - a data structure consisting of named fields of different types and preserving its state in Redis between command calls. Remembering the good old installation wizards for Windows applications, I've called forms as wizards. They're implemented as a separate [wizard](https://github.com/kozalosev/SadFavBot/tree/main/wizard) module.

Most message handlers that process messages implement the [WizardMessageHandler](https://github.com/kozalosev/SadFavBot/blob/42a0ec711d436b5e06396d81c8a09714a2ba3cd3/wizard/types.go#L19-L25) interface, which extends the *MessageHandler* so the handler can provide the following information to the caller:
* the name of the form under which it will be saved in Redis;
* a [wrapped](https://github.com/kozalosev/SadFavBot/blob/42a0ec711d436b5e06396d81c8a09714a2ba3cd3/wizard/state_storage.go#L17-L28) connection to Redis;
* a descriptor.

Descriptors
-----------
The descriptor is a description of form fields that is not stored in Redis but must be restored along with the state for processing of subsequent messages. It consists of descriptors of individual fields that allow you to specify:

* a label,
* validators,
* optionality,
* keyboard buttons.

The descriptor also contains a link to a function - the final action that will be executed when all required fields are filled. The function must match the signature of the [FormAction](https://github.com/kozalosev/SadFavBot/blob/42a0ec711d436b5e06396d81c8a09714a2ba3cd3/wizard/types.go#L8) type. Throughout the code, such functions are usually named according to the scheme `<handler/form name without suffix>Action`, which can cause confusion: `searchModeAction` is not a search function at all. 🙂

At application startup, descriptors of all implementations of *WizardMessageHandler* are [registered](https://github.com/kozalosev/SadFavBot/blob/42a0ec711d436b5e06396d81c8a09714a2ba3cd3/main.go#L59-L61) because otherwise they would only be taken into consideration when the corresponding command is first executed. However, in this case, when the bot was restarted, the user may encounter a state where he/she continues to fill out the form, but its description is no longer available in memory! For this situation, the text message under the `wizard.errors.state.missing` key is provided, which, however, should never be displayed in the current implementation.