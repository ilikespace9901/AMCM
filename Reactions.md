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
- SULF+OXYG = SO2 | (temp / 400)^10 / 20% | 100% at 855K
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
- CHLR + HYGN = HCL | (temp/580)^21% | 100% at 580K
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
- CUS + [TEMP > 493] = COPR + SULF + [PRESSURE + 1] and [TEMP + 20] | temp/1000)^5 * 50% | 100% at 1148.7K
## PDMN
- PDMN + [TEMP > 5031] = BDMM
## NO2
- NO2 + [ANY WATER] = HNO3 | 5%
## NH3
- NH3 + NO2 = NTRG + WATR | 5%
## HNO3
- HNO3 + [ANY METAL] = BRMT | 5%
- HNO3 + NH3 = AMNI | 33%
## AMNI
- AMNI + [TEMP > 453] = FIRE + WTRV + [PRESSURE + 1] + [TEMP + 50] | ((temp - 400) / 500)^3 * 50% | 100% at 1029.96K
## SLVR
- SLVR + SULF + [TEMP > 423] = AG2S
- SLVR + H2S = AG2S + HYGN | 10%
## AG2S
- AG2S + [ANY ACID] = SLVR + H2S | 5%
## SO2
- SO2 + OXYG + [VANM] = SO3 | ((temp - 673) / 50)^3 * 20% | 100% at 758.5K
## SO3
- SO3 + [ANY ORGANICS] = SO3 + FIRE | 50%
- SO3 + [ANY METAL] = SO3 + BRMT
- SO3 + [ANY WATER] = (SLFA:90% OR ACID:10%) + [TEMP + 50]
## SLFA
- SLFA + [ANY ORGANICS] = SLFA + CARB + [TEMP +50] | 50%
- SLFA + [ANY METAL] = SLFA + BRMT
- SLFA + [ANY WATER] = +100K + WATR | 50%
## BRAC
- BRAC + [TEMP > 373.15] = B2O3 + WTRV + [TEMP +20] | ((temp/400)^8)% | 100% at 711.3K
- BRAC + [ANY METAL] = BRAC + BRMT
## HCL
- HCL + [ANY ORGANICS] = HCL and CARB and +50K with 50%
- HCL + [ANY METAL] = HCL and BRMT
- HCL + [ANY WATER] = DHCL
- HCL + OXYG and [COPR] = WTRV and CHLR with (temp/690.115)^99)%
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
