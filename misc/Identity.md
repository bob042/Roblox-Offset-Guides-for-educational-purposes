**Credits to intnul (929338165783822337) for giving me an easier method to find this!!!**

# IdentityPTR

string `Current identity is %d`, first xref

```c
  int v7; // ebx
  __int128 v9; // [rsp+20h] [rbp-28h]

  v2 = sub_8840(a1: qword_861C4E8, a2: 1); // <-- look for this, first v_ in the function
  v3 = *(_OWORD *)v2;
  *(_QWORD *)(v2 + 48) = sub_1ED8B60;
  *(_QWORD *)(v2 + 24) = a1;
  v9 = v3;
  if ( (int)((__int64)(*(_QWORD *)(a1 + 96) - *(_QWORD *)(a1 + 88)) >> 4) <= 0 )
  {
    v7 = v3;
    sub_1C98240(a1: 0, a2: "Current identity is %d", (_DWORD)v3); // <-- you're there
    goto LABEL_13;
  }
  v4 = *(_QWORD *)(a1 + 96) - 16LL;
```

first v_ in the function that has qword_ or whatever it'll be as first arg, sub_ itself is the GetTlsPointer while the qword is IdentityPtr

GetTlsPointer: 0x8840

IdentityPtr: 0x861c4E8
