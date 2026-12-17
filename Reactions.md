This file contains all the reactions, theres some chance i forgot one though, temp is in K, *Italic* means its a catalyst and isnt consumed by the reaction, no reaction will be listed twice on 2 different elements
## LAVA
- LAVA(COPR) + LAVA(TIN) = BRNZ
- LAVA(LEAD) + LAVA(TELL) = PBTE
## CARB
- [PRESSURE > 80] + [TEMP > 1500] = PDMN | 0.5%
## NTRG
- NTRG + OXYG + [TEMP > 1273.15] = NO2 | 5%
- NTRG + HYGN + [IRON] + [PRESSURE > 8] + [TEMP > 723.15] = NH3 | 5%
- NTRG + NEUT = C14
## LN2
- TEMP>77.36 = NTRG
## BRON
- BRON+OXYG = B2O3
## B2O3
- B2O3+WATR = BRAC
## SULF
- SULF+HYGN = H2S | 5%/f
- SULF+IRON = FES | 5%/f
- SULF+OXYG = SO2 | (temp / 400)^10 / 20)% | 100% at 855K
## FES
- FES + [ANY ACID] = H2S | 100%
## H2S
- H2S + OXYG = SULF + H2O2 | 5%
## FLOR
- FLOR + [ANY METAL] = FLOR + BRMT | 2%
- FLOR + TUNG = WF6 | 5%
## LF2
- LF2 + [ANY METAL] = LF2 + BRMT | 2%
- LF2 + TUNG = WF6 | 5%
## ALNM
- ALNM + [NEIGHBOURS < 8] = ALUM with 0.15%
## ALUM
- ALUM + CARB + [TEMP > 2300] = ALMN + CO2 | 1%
## CHLR
- CHLR + [ANY WATER] = TCWR | 10%
- CHLR + SODI = SALT with | 20%
- CHLR + HYGN = HCL | (temp/580)^21)% | 100% at 580K
## SODI
- SODI + [ANY WATER] = NAOH + [TEMP + 50] + (HYGN:90% OR FIRE:10%) | 50%
## TCWR
- TCWR + PLNT = TCWR | 50%
## BRMN
- BRMN + SODI = NABR | 5%
- BRMN + [ANY WATER] = TCWR | 10%
## BRMV
- BRMV + [ANY WATER] = TCWR | 10%
## NABR
- NABR + CHLR = SALT + BRMN | 5%
## ZINC
- ZINC + [ANY ACID] = HYGN | 4%
## COPR
- COPR + SULF = CUS | 5%
## CUS
- CUS + [ANY ACID] = H2S + COPR | 5%
- CUS + [TEMP > 493] = COPR + SULF + [PRESSURE + 1] and [TEMP + 20] | (temp/1000)^5 * 50)%
## PDMN
- PDMN and temp > 5031 = BDMM
## NO2
- NO2 and WATR = HNO3 with 5%/f
## NH3
- NH3 and NO2 = NTRG and WATR with 5%/f
## HNO3
- HNO3 and any metal = BRMT with 5%/f
- HNO3 and NH3 = AMNI with 33%/f
## AMNI
- AMNI and temp > 443 = FIRE and WTRV and +1 pressure and +50K with ((temp - 400) / 500)^3 * 50)%/f
## SLVR
- SLVR and SULF = AG2S with ((temp / 1000)^4 * 10)%/f
- SLVR and H2S = AG2S with ((temp / 1000)^3 * 15)%/f
## AG2S
- AG2S and an acid = SLVR and H2S with 5%/f
## SO2
- SO2 and OXYG and *VANM* = SO3 with (temp - 673) / 50)^3 * 20)%/f
## SO3
- SO3 and any organics = SO3 and FIRE with 50%/f
- SO3 and any metal = SO3 and BRMT
- SO3 and any water = SLFA with 90% and ACID with 10% and +50K
## SLFA
- SLFA and any organics = SLFA and CARB and +50K with 50%/f
- SLFA and any metal = SLFA and BRMT
- SLFA and any water = +100K and WATR with 50%
- SLFA and temp > 611 = SFAV
## BRAC
- BRAC and temp > 373.15 = B2O3 and WTRV and +20K with ((temp/400)^8)%/f
- BRAC and any metal = BRAC and BRMT
## HCL
- HCL and any organics = HCL and CARB and +50K with 50%/f
- HCL and any metal = HCL and BRMT
- HCL and any water = DHCL
- HCL and OXYG and *COPR* = WTRV and CHLR with (temp/690.115)^99)%/f
## DHCL
- DHCL and any organics = DHCL and CARB and +50K with 50%/f
- DHCL and any metal = DHCL and BRMT
## NAOH
- NAOH and HCL = SALT and WATR with 5%/f
## H2O2
- H2O2 and any transition metal = WATR and OXYG and +30K with (15*log((temp-277.5)/2.6))%/f
- H2O2 and temp > 300.15 = WATR and OXYG and +30K with ((temp/308)^21)%/f
## N2H4
- N2H4 and IRID = NTRG and HYGN and NH3 with 5%/f
## SFAV
- SLFA and any organics = SFAV and CARB and +50K with 50%/f
- SFAV and any metal = SFAV and BRMT
- SFAV and any water = +100K and WATR with 50%
- SFAV and temp < 611 = SLFA
## NFPU
- NFPU and temp > 7474.15 = PLUT
- NFPU = URAN and NEUT at 0.005%/f
- NFPU = +20K with 0.1%/f and temp < random int 1-1000
## YEST
- YEST and 303 < temp < 317 = ETHN with 4%/f
- YEST and 303 < temp < 317 = ETHN with 3.33%/f
## C14
- C14 = NTRG and NEUT with 0.0005%/f
## HYGN
- HYGN and temp < 20.27 = LH2
## LH2
- LH2 and temp > 20.27 = HYGN
- LH2 = LH2 and +0.0001K
## GALL
- GALL and OXYG = SALT with 0.1%/f
## LGAL
- LGAL and OXYG = SALT with 0.1%/f
- LGAL and ALNM = weakened ALNM
- LGAL and NTRG and temp > 1500 = NTCT
## CESI
- CESI and any water = HYGN and +2 pres and +200K and CESI with 50%/f
- CESI = CESI + 1 life
- CESI and FIRE or BFIR or LAVA or PLSM = BFIR and +0.5 pres with 16.6%/f
## LIQC
- LIQC and any water = HYGN and +2 pres and +200K and LIQC with 50%/f
- LIQC and FIRE or BFIR or LAVA or PLSM = BFIR and +0.5 pres with 16.6%/f
## ARSN
- ARSN and temp > 817 and pres > 3 = LAVA
- ARSN and FIRE or BFIR or LAVA or PLSM = BFIR and +0.5 pres with 16.6%/f
- ARSN and HYGN = ASH3 with 75%/f
- ARSN and <8 neighbours = AROX with 0.15%/f
