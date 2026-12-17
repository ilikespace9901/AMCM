This file contains all the reactions, theres some chance i forgot one though, temp is in kelvins, *Italic* means its a catalyst and isnt consumed by the reaction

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
- CHLR + IRON = FECL
## SODI
- SODI + [ANY WATER] = NAOH + [TEMP + 50] + (HYGN:90%, FIRE:10%) | 50%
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
- SO3 + [ANY WATER] = (SLFA:90%, ACID:10%) + [TEMP + 50]
## SLFA
- SLFA + [ANY ORGANICS] = SLFA + CARB + [TEMP + 50] | 50%
- SLFA + [ANY METAL] = SLFA + BRMT
- SLFA + [ANY WATER] = +100K + WATR | 50%
## BRAC
- BRAC + [TEMP > 373.15] = B2O3 + WTRV + [TEMP + 20] | ((temp/400)^8)% | 100% at 711.3K
- BRAC + [ANY METAL] = BRAC + BRMT
## HCL
- HCL + [ANY ORGANICS] = HCL + CARB + [TEMP + 50] | 50%
- HCL + [ANY METAL] = HCL + BRMT
- HCL + [ANY WATER] = DHCL
- HCL + OXYG + [COPR] = WTRV + CHLR | (temp/690.115)^99% | 100% at 722.7K
## DHCL
- DHCL + [ANY ORGANICS] = DHCL + CARB + [TEMP + 50] | 50%
- DHCL + [ANY METAL] = DHCL + BRMT
## NAOH
- NAOH + HCL = SALT + WATR | 5%
- NAOH + DHCL = SALT + WATR | 5%
- NAOH + HNO3 = SDNI + WATR + [TEMP + 500]
## H2O2
- H2O2 + [ANY TRANSITION METAL] = WATR + OXYG + [TEMP + 30] | 100%
- H2O2 + [temp > 300.15] = WATR + OXYG + [TEMP + 30] | ((temp/308)^21)% | 100% at 308K
## N2H4
- N2H4 + IRID = NTRG + HYGN + NH3 with 5%
## SFAV
- SFAV + [ANY ORGANICS] = SFAV + CARB + [TEMP + 50] | 50%
- SFAV + [ANY METAL] = SFAV + BRMT
- SFAV + [ANY WATER] = [TEMP + 100] + (WATR:50%)
## NFPU
- NFPU + [TEMP > 7474.15] = PLUT
- NFPU = URAN + NEUT | 0.005%
- NFPU = [TEMP + 20] and [TEMP + random(1, 1000)] | 0.1%
## YEST
- YEST + [TEMP < 317] + [TEMP > 303] = ETHN | 4%
- YEST + [TEMP < 317] + [TEMP > 303] = GLYC | 3.33%
## C14
- C14 = NTRG + NEUT | 0.0005%
## HYGN
- HYGN + [TEMP < 20.27] = LH2
## LH2
- LH2 + [TEMP > 20.27] = HYGN
- LH2 = LH2 + [TEMP + 0.0001]
## GALL
- GALL + OXYG = SALT | 0.1%
## LGAL
- LGAL + OXYG = SALT | 0.1%
- LGAL + NTRG + [TEMP > 1500] = NTCT
## CESI
- CESI + [ANY WATER] = HYGN + [PRESSURE + 2] + [TEMP + 200] + CESI | 50%
- CESI = CESI + [LIFE + 1]
- CESI + FIRE = BFIR + [PRESSURE + 0.5] | 16.6%
## LIQC
- LIQC + [ANY WATER] = HYGN + [PRESSURE + 2] + [TEMP + 200] + LIQC | 50%
- LIQC + FIRE = BFIR + [PRESSURE + 0.5] | 16.6%
## ARSN
- ARSN + [TEMP > 817] + [PRESSURE > 3] = LAVA
- ARSN + FIRE = BFIR + [PRESSURE + 0.5] | 16.6%
- ARSN + HYGN = ASH3 | 75%
- ARSN + [NEIGHBOURS < 8] = AROX | 0.15%
## CALC
- CALC + OXYG = CAO | 5%
- CALC + CAO = CAO | 0.5%
- CALC + [ANY WATER] = CAOH + HYGN + [TEMP + 50] | 5%
## CAO
- CAO + HCL = CACL + OXYG | 100%
- CAO + CO2 = CACB + (CO2:66.6%) | 1%
- CAO + [ANY WATER] = CAOH + HYGN + [TEMP + 50] | 5%
## CAOH
- CAOH + [TEMP > 815] = CAO + WATR
- CAOH + CO2 = CACB + (CO2:75%) | 1%
- CAOH + HCL = CACL + OXYG | 100%
## CACB
- CACB + [TEMP > 1250] = CO2 + CAO
- CACB + HCL = WATR + CO2 + CACL
## CACL
- CACL + [ANY WATER] = SLTW + (CALC:50%, CHLR:50%) | 0.2%
## NO
- NO + NTRG = N2O | 1%
- NO + OXYG = NO2 | 1%
## CH4
- CH4 + NH3 + [PTNM] = HCYN + HYGN
- CH4 + WTRV + [TEMP > 1073.15] + [PRESSURE > 5] = ACET + HYGN + [TEMP - 50]
## C2H4
- C2H4 + [IRID] + [TEMP > 473.15] + [PRESSURE > 7] = XYLN
- C2H4 + HCL + [ALUM] + [TEMP > 523.15] = EDC + WATR | 1%
- C2H4 + HCL + OXYG + [ALUM] + [TEMP > 523.15] = EDC + WATR | 10%
- C2H4 + HCL + [FECL] = EDC | 2%
- C2H4 + OXYG + [SLVR] + [TEMP > 473.15] + [TEMP < 573.15] + [PRESSURE > 10] + [PRESSURE < 30] = PTA
## ACET
- ACET + [ANY METAL] = ACET + BRMT | 5%
- ACET + C2H4 = VACT + WATR | 1%
- ACET + C2H4 + OXYG = VACT + WATR | 10%
## EDC
- EDC + [TEMP > 773.15] + [PRESSURE > 15] = VCM + HCL
## FECL
- FECL + [TEMP > 589] = GAS | 0.1%
- FECL + WATR = DSTW + (FECL:99%, RESD:1%)
# XYLN
- XYLN + ACET + [CBLT] + [TEMP > 448.15] + [TEMP < 498.15] + [PRESSURE > 15] + [PRESSURE < 30] = PTA + WATR | 1%
- XYLN + ACET + OXYG + [CBLT] + [TEMP > 448.15] + [TEMP < 498.15] + [PRESSURE > 15] + [PRESSURE < 30] = PTA + WATR | 10%
## ETGL
- ETGL + WATR = SLTW + (ETGL:50%)
- ETGL + PTA + [TEMP > 513.15] + [TEMP < 533.15] + [PRESSURE > 3] + [PRESSURE < 5] = BHET
## BHET
- BHET + TTAN +;[TEMP > 543] + [TEMP < 563] + [PRESSURE < 0] = BHET + TTAN
