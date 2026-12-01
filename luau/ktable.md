# KTable

search for string ``Trying to call method on object of type: `%s` with incorrect arguments``

```asm
.rdata:0000000006F70910 aTryingToCallMe db 'Trying to call method on object of type: `%s` with incorrect argu'
.rdata:0000000006F70910                                         ; DATA XREF: sub_413BD90+B9↑o
.rdata:0000000006F70910                                         ; sub_4143B70+112↑o ...
```

first xref, decompile

```c
  v9 = (const char *)(v3 + 24);
  if ( v9 == nullptr )
LABEL_11:
    sub_4C64F00(a1: "Trying to call method on object of type: `%s` with incorrect arguments.", a2); // <-- you're there
  if ( v7 < 0
    || (v12 = qword_85EBAB0[v7], (v10 = (__int64 (__fastcall **)(__int64))sub_EAB840(a1: a3, a2: &v12)) == nullptr) ) // <-- its located here, the qword_ or whatever it'll be for you is the Ktable
  {
    sub_4C64F00(a1: "%s is not a valid member of %s", v9, a2);
  }
  return (*v10)(a1);
```

so the offset is 0x85EBAB0
