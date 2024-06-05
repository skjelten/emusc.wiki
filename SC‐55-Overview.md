This page is work in progress. Please ignore for now.


```
                     ┌─────────┐   ┌─────────┐            
                     │  LFO 1  │   │  LFO 2  │            
                     └─┬──┬───┬┘   └─┬──┬───┬┘            
               ┌───────┘  └─┐ └──────┼──┼─┐ │             
               │ ┌──────────┼────────┘  │ │ │             
               │ │          │ ┌─────────┘ │ │             
               ▼ ▼          ▼ ▼           ▼ ▼             
            ┌───────┐    ┌───────┐    ┌───────┐           
Partial 1   │ PCM   ├─┐─►│ Filter├─┐─►│ Level ├─┐───► Output
Partial 2   └───────┘ │  └───────┘ |  └───────┘ |          
              └───────┘    └───────┘    └───────┘
                ▲            ▲            ▲               
                │            │            │               
           ┌────┴────┐  ┌────┴────┐  ┌────┴────┐          
           │ Pitch   │  │ TVF     │  │ TVA     │          
           │ Envelope│  │ Envelope│  │ Envelope│          
           └─────────┘  └─────────┘  └─────────┘          

   Fig. 1: System overview
```

```
        Reverb send level    ┌─────────┐  Reverb level             
      ┌───────────>─────►+──►│ Reverb  ├──────>────────┐           
      │           x16    ▲   └─────────┘               │           
      │                  │ Chorus send level to reverb │           
      │                  └────────<──────┐             │           
      │                                  │             │           
      │ Chorus send level    ┌─────────┐ │Chorus level ▼           
      ├───────────>─────────►│ Chorus  ├─┴────>───────►+           
      │           x16        └─────────┘               │            
Parts │                                                ▼           
==>===┴===============================================►+===► Output
  x16                                                              

   Fig. 2: System effects (chorus and reverb) overview
```