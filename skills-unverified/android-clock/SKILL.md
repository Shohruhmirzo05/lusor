---
name: android-clock
description: Create and start a two-minute countdown in the AOSP Android Clock app from an empty Timer setup. Use for this countdown workflow without modifying existing timers.
keywords: [android, clock, timer, countdown, two minutes, start timer]
platform: android
app_package: com.android.deskclock
---

# Android Clock: start a two-minute timer

## Confirm the empty setup

Open the AOSP Clock app and select Timer. Confirm the foreground package is `com.android.deskclock`. This is not the Google Clock app or the iPhone Clock app.

Proceed only if the Timer setup screen is visible, has no existing timer in view, and the setup time is zero. Find `timer_setup_time` and read its visible text or accessibility description. The starting value should be `00h 00m 00s`.

If an existing timer or a different duration is present, preserve it. Stop instead of clearing, replacing, or adding another timer.

## Enter and start the countdown

1. Find the digit key `timer_setup_digit_2` on the current screen. Tap it once using its current reference and sequence. Read the screen again and confirm the setup time is two seconds.
2. Tap `timer_setup_digit_0` once. Read again and confirm the setup time is twenty seconds.
3. Tap the zero key once more using a new reference. Read again and confirm the actual setup time is two minutes, `00h 02m 00s`.
4. Find the unique Start control with resource ID `fab` and its Start accessibility label. Tap it once only after the two-minute duration has been verified.
5. Read the resulting screen and locate the sole countdown using `timer_time_text`. Confirm the current remaining time is greater than zero and no more than 120 seconds. Wait briefly, then take a fresh reading and confirm that the remaining time is lower. This establishes that the timer is running.

## Resource IDs and safe recovery

In direct state output, Android resource IDs may include the complete package prefix, such as `com.android.deskclock:id/timer_setup_time`. In code mode, the resource field `res` may contain only its final component, such as `timer_setup_time`. Match these forms only after confirming the foreground app identity.

Refresh the snapshot after each action. Never reuse a reference from an older snapshot. If a tap response is uncertain, inspect the current setup value or countdown rather than repeating the tap. If the current state is unexpected, ambiguous, or cannot be verified, stop and report the observable state. Do not toggle Start again.

## Tested scope

This workflow was tested for a two-minute countdown on an Android 14 (API 34) AOSP emulator with Clock app version 14 and local Lusor CLI version 0.2.10.

Pause, resume, reset, and deletion are outside this skill's tested scope. Do not use this skill to perform those actions.
