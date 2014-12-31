# triggering failsafe from signal lost

**failsafe_delay** = 10

**failsafe_off_delay** = 200

**failsafe_throttle** = 1200


# triggering failsafe from live rx

**failsafe_detect_threshold** = 985

if transmitter throttle does go under failsafe_detect_threshold value it will trigger the failsafe.

If you don't plan to use this feature mod your transmitter endpoints so that throttle does not go under 1000