# CubeTextures

string `AnalyticsPoints` first xref

```asm
.rdata:000000000700CA58 aAnalyticspoint_1 db 'AnalyticsPoints',0
.rdata:000000000700CA58                                         ; DATA XREF: sub_2DF6870+177↑o
```

offset is 0x2DF6870

# DrawSkyEnv

string `AdvSkyRGBELinearEnvFS`

```asm
.rdata:0000000007076808 aAdvskyrgbeline db 'AdvSkyRGBELinearEnvFS',0
.rdata:0000000007076808                                         ; DATA XREF: sub_3747BC0+6ED↑o
```
yes first xref 0x3747BC0
this shit covers DrawCubeCall, DrawSkyPixel, DrawStars, DrawSun its all handled by same shit so they have same rva lmao

# SkyGroup

string `RenderAdvSkyGroup` first xref

```asm
.data:000000000829A3F8 qword_829A3F8   dq 300h                 ; DATA XREF: sub_3CD63D0:loc_3CD66AC↑r
.data:000000000829A3F8                                         ; sub_3CD63D0+30E↑r ...
```

that qword or whatever it'll be is the offset

0x829A3F8

# SkyThread

`AdvSkyKickWake` first xref

```asm
.rdata:0000000007076590 aAdvskykickwake db 'AdvSkyKickWake',0   ; DATA XREF: sub_3744320+1F2↑o
```

0x3744320
