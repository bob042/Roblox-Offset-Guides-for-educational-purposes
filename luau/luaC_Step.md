**Credits to intnul (929338165783822337) for giving me an easier method to find this!!! Thanks for making this even better**

# LuaC_Step

search for string `Current asset id is %lld` (or `current identity`), first xref 
```c
  }
  if ( (unsigned int)sub_2407640(a1, a2: v4) != 0 )
  {
    if ( *(_QWORD *)(*(_QWORD *)(a1 + 72) + 8LL) >= **(_QWORD **)(a1 + 72) )
      sub_2395AB0(a1, a2: 1); // <-- look for this
    v4 = *(_QWORD *)(a1 + 96) - 16LL;
LABEL_10:
    v6 = (const char *)(*(_QWORD *)v4 + 24LL);
    goto LABEL_11;
  }
  v6 = nullptr;
LABEL_11:
  v7 = v9;
  sub_1C98240(a1: 0, a2: "%s %d", v6, (_DWORD)v9); 
LABEL_13:
  if ( v7 == 5 && *((_QWORD *)&v9 + 1) != 0 )
    sub_1C98240(a1: 0, a2: "Current asset id is %lld", *((_QWORD *)&v9 + 1)); // <-- you're there
  return 0;
```

just look for rva that is under other rva that has != 0

<img width="508" height="177" alt="image" src="https://github.com/user-attachments/assets/df9fe821-5915-4e1b-b940-4bd1dba99507" />

as this image suggests, under != 0

<details>

<summary><b>verify</b></summary>

soooo, takes 2 args, supposedly, inside of it scroll down and look for like

```c
        v24 = (double)v23;
      v25 = *(_DWORD *)(v2 + 19128) & 0x1F;
      v26 = *(double *)(v2 + 19168) - *(double *)(v2 + 19160);
      v27 = (*(_QWORD *)(v2 + 19136) - *(_QWORD *)(v2 + 19152)) >> 10;
      v28 = *(_DWORD *)(v2 + 4 * v25 + 19000);
      *(_DWORD *)(v2 + 4 * v25 + 19000) = v27;
      ++*(_DWORD *)(v2 + 19128);
      *(_DWORD *)(v2 + 19132) += v27 - v28;
      v29 = (__int64)(v24 / v19 * v26);
      v30 = ((double)(int)v27 * 0.405 + (double)*(int *)(v2 + 19132) * 0.24300000000000002) * 1024.0;
      v22 = *(_QWORD *)(v2 + 16);
      v31 = v21 - (__int64)v30 - v29;
      if ( v31 >= v22 )
      {
        v22 = v21 - (__int64)v30 - v29;
        if ( v31 > v21 )
          v22 = v21;
      }
```

i think thats good
  
</details>
