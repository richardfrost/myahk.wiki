##### MyAHK-Build.ahk
```
	; Disable all shortcuts
	GroupAdd, DisabledWindows, ahk_exe Overwatch.exe
	GroupAdd, DisabledWindows, ahk_exe notepad.exe ;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;


	;************************************************;
	; Timers
	;************************************************;
	; Watch for disabled Windows
	DisabledWindowTimer:
		checkDisabledWindow()
	Return

	NagsTimer:
		CheckForNags()
	Return

	NotDisabledWindowTimer:
		checkNotDisabledWindow()
	Return

	checkDisabledWindow() {
		IfWinActive ahk_group DisabledWindows
		{
			; Monitor for leaving disabled windows
			SetTimer, DisabledWindowTimer, Off
			SetTimer, NotDisabledWindowTimer, 5

			If (A_IsSuspended = 0)
			{
				Suspend On ; Disable hotkeys
			}
			Return
		}
	}

	checkNotDisabledWindow() {
		IfWinNotActive ahk_group DisabledWindows
		{
			; Monitor for leaving disabled windows
			SetTimer, NotDisabledWindowTimer, Off
			SetTimer, DisabledWindowTimer, 10

			; Only unsuspend when not manually suspended
			If (A_IsSuspended = 1 && ahk_disabled = 0)
			{
				Suspend Off ; Enable hotkeys
			}
			Return
		}
	}

	checkForNags() {
		IfWinActive ahk_group NagWindows
		{
			WinClose
			Return
		}
	}
```

##### Scripts/Autohotkey.ahk
```
Global ahk_disabled = 0

; Reload the main AHK Script
RShift & LShift::
LShift & RShift::
	If A_IsCompiled <> 1 ; If the script is not compiled in an .exe
			Run, %A_ScriptFullPath%
	Else
		Reload
Return

; Exit AutoHotKey
^!Backspace::
	TransparentWindow("Closing AHK", 450)
	ExitApp
Return

; Suspend & Pause AutoHotKey
!Pause::
	Suspend ; Suspend hotkeys

	; Has to be after suspend or it won't be able to un-suspend with the same key.
	If A_IsSuspended = 1
	{
		If ahk_disabled = 0
		{
			TransparentWindow("AHK Disabled", 400)
		}
		ahk_disabled = 1
	}

	If A_IsSuspended = 0
	{
		If ahk_disabled = 1
		{
			TransparentWindow("AHK Enabled", 400)
		}
		ahk_disabled = 0
	}

	Pause, Toggle, 1 ; Pause running threads
Return

```