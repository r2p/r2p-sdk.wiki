## Publisher

The following code instantiate a publisher of messages of type "LedMsg" on the topic "led".

```c++
/*
 * Led publisher node
 */
void ledpub_node(void * arg) {
	Node node("pubnode");
	Publisher<LedMsg> led_pub;
	bool state = 0;

	node.advertise(led_pub, "led");

	for (;;) {
		LedMsg *msgp;
		if (led_pub.alloc(msgp)) {
			msgp->led = 1;
			msgp->value = state;
			state = !state;
			led_pub.publish(msgp);
		}

		chThdSleepMilliseconds(500);
	}

}

    
```