- [x] ver:str
- [x] Osc window:
  + [x] X-zoom:int
  + [ ] *Width:int*
  + [ ] *Col1 widths:int*
  + [ ] *X-position:?*
- [x] Mode:
  + [x] PorS:bool
  + [x] ViewAs:enum
  + [x] Shifted/Y-centered:bool
- [x] Ptr positions:
  + [x] MainPtr:&xi;
  + [x] SC ptrs:(&Xi;, width:int)
  + [x] TmpPtrs:&Xi;[]
- [x] Bar *(in tables)*:
  + [x] Signals:
    - [x] Show:bool
    - [x] *color:rgb*
    - [x] *style:enum*
    - [x] MsrPtrs:&Xi;[]
    - [x] LvlPtrs:float[] *(%)*
  + [x] Height:int (px, A-sig)
  + [x] Y-zoom:int
  + [ ] *Y-position:?*
- [x] Tools:
  + [x] CVD:
    - [x] Show:bool
    - [x] Base:int
    - [x] Used:int[]
  + [x] HD:
    - [x] Show:bool
    - [x] Used:int[]
  + [x] OMP:
    - [x] Show:bool
    - [x] Used:int[6]
- [ ] *CRC*:
  - [ ] A-sigs:int
  - [ ] B-sigs:int
  - [ ] Samples:int
  - [ ] Rate:int (!)
  - [ ] iz:&Xi;
