Welcome to the FreeRTOS-Cortex-M0 wiki!

Here you can find useful hints and information about FreeRTOS.


***

Usage of realloc in class String():
Do not operate resizing string actions, when running the scheduler. Please keep in mind, to call method reserve() of any String object in pre-threating context. Here is an code example:

1. Have a look on setupCli(). It is called in the common setup() hook:
```````````
//The setup function is called once at startup of the sketch
void setup() {
	SerialUSB.begin(115200);

	// setup CLI
	setupCli();

	// IO config
	pinMode(LED13, OUTPUT);

	// tasks
	xTaskCreate(loopTask, "LOOP", 256, NULL, tskIDLE_PRIORITY, NULL);
	xTaskCreate(rcTask, "RC", 128, NULL, tskIDLE_PRIORITY + 1, NULL);

	rtos_run();
}
```````````

2. That is inside setupCli():

```````````
static char _arguments[256];
static String _args = String();
static String _s = String();

void setupCli() {
	_args.reserve(256);
	_s.reserve(256);
}
```````````


Now you can use the String objects _args and _s in regular way. But do not operate them under resizing conditions!
