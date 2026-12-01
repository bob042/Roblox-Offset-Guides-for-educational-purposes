# LuaD_Throw

search for string `stack overflow`, first xref decompile:

```c
  sub_241E290(a1, a2: "stack overflow");
  sub_2379090(a1);
```

double click the second rva 

```c
void __fastcall __noreturn sub_2379090(__int64 a1)
{
  sub_237AE80(a1, a2: 2u);
}
```

sub_237AE80 is the luaD_throw, so the offset is 0x237AE80
