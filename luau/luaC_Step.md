# LuaC_Step

search for string `ProceduralModel Attributes.{} does not contain a valid attribute value.`, first xref 
```c
                            v193 = 0;
LABEL_353:
                            v244.m128i_i64[0] = (__int64)"ProceduralModel Attributes.{} does not contain a valid attribute value."; // <-- you're there
                            v244.m128i_i64[1] = 71;
                            v246.m128i_i64[0] = v193;
                            v267 = v246;
                            v243.m128i_i64[0] = 12;
                            v243.m128i_i64[1] = (__int64)&v267;
                            v247 = v243;
                            v248 = v244;
                            sub_1C97BB0(a1: 3, a2: &v248, a3: &v247);
                            goto LABEL_354;
                          }
                          if ( *(_QWORD *)(*(_QWORD *)(a2 + 72) + 8LL) >= **(_QWORD **)(a2 + 72) )
                          {
                            LOBYTE(v192) = 1;
                            sub_2395AB0(a1: a2, a2: v192); // <-- luaC_Step
                          }
                          v190 = *(_QWORD *)(a2 + 96) - 16LL;
```

basically, under the string and under LOBYTE(v___) = 1

so the offset is 0x2395AB0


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
