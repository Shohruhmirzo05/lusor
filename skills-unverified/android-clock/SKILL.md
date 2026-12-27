---
name: android-clock
description: Enter and correct a countdown duration in the AOSP Android Clock app, start a timer from an empty setup, or open and cancel a new timer setup without changing an existing countdown.
keywords: [android, clock, timer, countdown, hours, minutes, seconds, keypad, backspace]
platform: android
app_package: com.android.deskclock
---

# Android Clock timers

## Confirm the current Timer screen

Open the AOSP Clock app and select Timer. Confirm the foreground package is `com.android.deskclock`. This is not the Google Clock app or iPhone Clock.

Read the current screen before acting. An empty Timer setup has a numeric keypad and `timer_setup_time`, initially displayed as `00h 00m 00s`. A timer that already exists instead shows `timer_time_text`, a countdown control, and Add Timer and Delete controls. Do not assume the existing timer is the one the user wants to change.

## Enter an arbitrary requested duration

Convert the requested duration to hours, minutes and seconds. Use minutes and seconds from 00 to 59, and a nonzero duration that fits the six-digit HHMMSS display. Enter the digit sequence left to right; the keypad fills the display from the right, so each new digit shifts the previous digits left.

1. Start from an empty setup unless the user specifically asks to correct or replace an existing input.
2. Locate each number by its keypad resource ID, `timer_setup_digit_0` through `timer_setup_digit_9`.
3. Tap the next digit once using the current element reference and sequence. Read `timer_setup_time` again and compare the whole displayed duration with the expected intermediate value before continuing.
4. For example, two minutes uses `2`, `0`, `0`. One hour, two minutes and three seconds uses `1`, `0`, `2`, `0`, `3`. Six digits `1`, `2`, `3`, `4`, `5`, `6` produce `12h 34m 56s`.
5. Verify the full displayed duration, not just the last digit. Never start a timer if it differs from the request.

## Correct or clear setup input

Use the setup backspace control `timer_setup_delete` to remove the rightmost entered digit. The remaining digits shift right again. For example, backspace after `12h 34m 56s` produces `01h 23m 45s`.

To correct an error, tap backspace once, verify the new value, then enter the correct digit. To clear the setup when requested, repeat backspace one tap at a time, checking the full value after each tap, until the display reads zero. Do not use the Delete control on an existing running timer to correct keypad input.

## Start and verify a countdown

Find the unique `fab` Start control. Tap Start only once after confirming the correct nonzero duration.

Read the resulting timer using `timer_time_text`. The remaining time should be positive and no greater than the requested duration. Wait briefly and take a fresh reading. Confirm the remaining time has decreased before reporting that the timer is running.

If the response is uncertain, inspect the actual screen instead of tapping Start again.

## When a timer already exists

Preserve the existing countdown unless the user's request specifically identifies it and authorizes a change. If the request is to inspect or begin another setup, locate the visible Add Timer control (`right_button`). It opens a separate empty timer setup. Cancel (`left_button` on that setup) returns to the existing timer.

After Cancel, verify that the original timer is still present and that its state and remaining time are consistent with it continuing. Do not use Delete to close the new setup. If there are multiple timers, or the intended timer cannot be identified, stop and ask which timer the user means.

Opening and cancelling a new setup while an existing countdown runs was tested. Starting a second concurrent timer, pausing, resuming, resetting and deleting an existing timer are outside the validated scope of this skill. A pause tap was acknowledged during testing, but the actual resulting timer state could not be independently observed. Do not claim that any of these lifecycle actions succeeded.

## Resource IDs and safe recovery

Direct-state IDs may contain the full Android package prefix, for example `com.android.deskclock:id/timer_setup_time`. Code-mode resource field `res` may contain only the final component, `timer_setup_time`. Normalize these forms only after confirming the foreground app identity.

Refresh the screen after every mutation. If a tap is stale, a current snapshot is required before another action. If a response is uncertain, inspect the full expected postcondition instead of repeating a digit or a toggle. Stop on an unexpected screen or ambiguous target.

## Tested scope

Observed on an Android 14 (API 34) AOSP emulator with Clock app version 14 and local Lusor CLI 0.2.10. Tested six-digit entry, single backspace, clearing via repeated backspace, one-hour countdown input and start, and Add Timer then Cancel while an existing countdown continued. The original two-minute creation/start workflow was also tested in earlier runs. Verified examples include 12h 34m 56s input, backspace to 01h 23m 45s, clearing to zero, starting 01h 02m 03s and observing its countdown decrease, and preserving that countdown through Add Timer then Cancel.
