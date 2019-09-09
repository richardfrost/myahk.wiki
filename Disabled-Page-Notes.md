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

##### Test
```
; Disable all shortcuts
; (GroupAdd Lines are also included in MyAHK-Build.ahk, duplicates are ignored)
; GroupAdd, DisabledWindows, ahk_exe Overwatch.exe
; GroupAdd, DisabledWindows, ahk_exe notepad.exe ;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
; global ahk_disabled := 0


; ; OnWin("Active", ["ahk_exe Overwatch.exe", "ahk_exe notepad.exe"], Func("DisabledWindowsActive"))
; OnWin("Active", "ahk_exe notepad.exe", Func("DisabledWindowsActive"))
; ; MsgBox "Disabled Window"

; DisabledWindowsActive(this) {
; 	s:=this.event
; 	msgbox,%s%
; 	Exit
; }

; OnWin("Exist","Notepad",Func("Callback_Event"))

; Callback_Event(this){
;     ;Do stuff
;     s:=this.event
;     msgbox,%s%
;     Exit
; }


; SetTimer DisabledWindowsTimer
; return

; DisabledWindowsTimer:


; Run, notepad.exe
; WinWaitActive, Untitled - Notepad, , 2
; if ErrorLevel
; {
;     MsgBox, WinWait timed out.
;     return
; }
; else
;     WinMinimize  ; minimize the window found by WinWaitActive.

; Disable hotkeys in DisableWindows group
; Only when not explicitly paused
; WinWaitActive ahk_group DisabledWindows 0
; if ErrorLevel {
; 	; If (ahk_disabled = 0)
; 	; {
; 		Suspend On ; suspend hotkeys
; 		Pause On
; 	; } Else {
; 		msgbox "the other"
; 	; }
; } else
; 	msgbox "In here"

; #IfWinNotActive ahk_group DisabledWindows
; 	msgbox "In here 2"
; 	If (ahk_disabled = 0)
; 	{
; 		Suspend Off ; restore hotkeys
; 		Pause Off
; 	} else {
; 		msgbox "the other 2"
; 	}
; #IfWinNotActive
```