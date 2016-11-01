```AutoHotkey
; This should be replaced by whatever your native language is. See 
; http://msdn.microsoft.com/en-us/library/dd318693%28v=vs.85%29.aspx
; for the language identifiers list.
ru := DllCall("LoadKeyboardLayout", "Str", "00000419", "Int", 1)
en := DllCall("LoadKeyboardLayout", "Str", "00000409", "Int", 1)
jp := DllCall("LoadKeyboardLayout", "Str", "00000411", "Int", 1)

switch_lang(from, to)
{
    w := DllCall("GetForegroundWindow")
    pid := DllCall("GetWindowThreadProcessId", "UInt", w, "Ptr", 0)
    l := DllCall("GetKeyboardLayout", "UInt", pid)
    if (l = from) 
    {
        PostMessage 0x50, 0, %to%,, A
    }
    else
    {
    	PostMessage 0x50, 0, %from%,, A
    }
}

^Shift::
    switch_lang(en, ru)
    state := 1
    return

!Shift::
    switch_lang(jp, ru)
    return

!CapsLock::
    PostMessage 0x50, 0, %jp%,, A
    return

!`::
    PostMessage 0x50, 0, %jp%,, A
    return

; Switch system date to some predefined date and back by pressing F1

split_time(ts)
{
  RegexMatch(ts, "O)(\d{4})(\d\d)(\d\d)(\d\d)(\d\d)(\d\d)", match)
  obj := Object()
  Loop, % match.Count
    obj[A_Index] := match[A_Index]
  return obj
}

set_time(year=1601, month=1, day=1, hour=0, minute=0, second=0, millisecond=0)
{
;Requires admin privileges to run
;SYSTEMTIME struct
;http://msdn.microsoft.com/en-us/library/windows/desktop/ms724950(v=vs.85).aspx
  VarSetCapacity(newtime, 16)
  ,Numput(year, newtime, 0, "short")  ;Year (1601-30827)
  ,Numput(month, newtime, 2, "short")  ;Month (1-12)
  ,Numput(0, newtime, 4, "short")  ;Day of week - ignored
  ,Numput(day, newtime, 6, "short")  ;Day (1-31)
  ,Numput(hour, newtime, 8, "ushort")  ;Hour (0-23)
  ,Numput(minute, newtime, 10, "short")  ;Minute (0-59)
  ,Numput(second, newtime, 12, "short")  ;Second (0-59)
  ,Numput(millisecond, newtime, 14, "short")  ;Millisecond (0-999)
  DllCall("SetLocalTime", "ptr", &newtime)
}

past := 0
F1::
    if (past > 0)
    {
        cur_time := split_time(A_Now)
        if (cur_time[3] != past_time[3])
        {
            saved_time += 1, Days
        }
        restored := split_time(saved_time)
        restored[4] := cur_time[4]
        restored[5] := cur_time[5]
        restored[6] := cur_time[6]
        set_time(restored*)
        past := 0
    }
    else
    {
        saved_time := A_Now
        past_time := split_time(saved_time)
        past_time[1] := 2016
        past_time[2] := 10
        past_time[3] := 14
        set_time(past_time*)
        past := 1
    }
    return
```