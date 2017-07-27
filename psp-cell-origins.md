* Availability = Demand Met of WR = Sum of simultaneous peak demands of all constituents(get manually from each const)
* Shortfall MW of WR = Sum of unsh ls + sch ls + freq corr LS of all consts of WR
* Requirement = Demand met + shortfall
* Section 2 Freq cells from PMU data
* Section 3 Generation, Drawal and Shortage in State or Control Area all from const sheet
* Section 4 State's Demand Met comes from STATE_RAW sheet and SCHUPD_STATE sheet
* Section 5 Regional Entity-Generators (CGS/UMPP) comes from GEN_RAW sheet and SCHUPD_GEN sheet
* Section 6 Regional Entity-Generators (IPP) comes from GEN_RAW sheet and SCHUPD_GEN sheet
* Section 7 Inter regional Exchange comes from SCHEDULE_COMP and IRE_DATA sheet
* Section 8 and 9 Voltage Profile-765 kV comes from SCHUPD_VOLT sheet
* Section 10 STOA (Bilateral & PX) comes from SCHEDULE_COMP sheet
* State Generators data comes from SCHUPD_STATE_GEN sheet
* Section 11 No of Zero crossing of UI of States comes from SIGN_CHANGE sheet