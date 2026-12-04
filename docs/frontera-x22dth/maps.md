# Maps

Addresses are file offsets. “Header” is the start of the map description (axes), “Data” is the first value cell. ECM Titanium usually shows the data address, sometimes one word earlier.

Units: fuel 0.01 mg/stroke, air mass 0.1 mg/stroke, pressure in mbar absolute, temperatures in 0.1 K (2731 = 0 °C). Map values are not listed here.

## Key maps for Stage 1

| Data | Header | Titanium | What it is according to the code |
| --- | --- | --- | --- |
| 0x3BA70 | 0x3BA44 | Torque limiter 2 | fuel limit vs rpm, **active copy** |
| 0x3B8EA | 0x3B8BE | Torque limiter 1 | second copy, blended with factor 0 — no effect on fuelling |
| 0x3BB40 | 0x3BB14 | Injection at part throttle | **active smoke limiter**: rpm × air mass |
| 0x3B55A | 0x3B52E | Injection ext | smoke limiter copy, factor from 0x3B926 (0 in stock) — no effect on fuelling |
| 0x3C496 | 0x3C46E | Turbo pressure | boost setpoint, 9×7 |
| 0x3C3AA | — | — | boost setpoint ceiling (constant), 2100 mbar in stock |
| 0x398B8 | 0x39886 | Driver's wish | fuel vs pedal, 13×8 |
| 0x3CD30 | 0x3CD00 | — | VP44 start-of-injection request — **not a limiter** |
| 0x3C8A2 | 0x3C876 | — | boost valve pilot duty |
| 0x3A308 | 0x3A2CE | Phase of injection | per the code, EGR air-mass setpoint; disputed, leave alone |
| 0x39684 | 0x39662 | — | 8×5 rpm × coolant, fuel coordinator; not EGR |

## All 95 maps tied to code

H = role supported by code, M = conditional or partly traced, L = exact physical meaning unresolved. Three timing maps are reached through RAM CD1E.

| Header | Data | Type | Size | X ID | Y ID | Role | Conf. | Task | Evidence / limits |
|---|---|---|---|---|---|---|---|---|---|
| 0x391DA | 0x391E2 | 1D | 2×1 | 0xDC5C | — | Internal DC5C characteristic in fuel coordination | L | 2327C 2329C | Result feeds C116/C206; input and output units remain unknown. Calls: 023518. |
| 0x39512 | 0x3953A | 2D | 8×8 | 0xE08A | 0xE23C | Signed coordinator table versus rpm and E23C | L | 2327C 2329C | Result feeds CC5A; the idle interpretation and E23C units are not established. Calls: 023BAE. |
| 0x395BA | 0x395E2 | 2D | 8×8 | 0xE08A | 0xE238 | Fuel-to-torque-model conversion | L | 2327C 2329C | The output is a model quantity; a conversion to Nm is not established. Calls: 023D2A,023DE6. |
| 0x39662 | 0x39684 | 2D | 8×5 | 0xE08A | 0xC002 | Temperature-dependent torque-model term | L | 2327C 2329C | Inputs are rpm and coolant. A friction interpretation is plausible, not proved. Calls: 023B4A. |
| 0x396D4 | 0x39706 | 2D | 13×8 | 0xE08A | 0xE240 | Torque-model conversion versus rpm and E240 | L | 2327C 2329C | Result feeds local C118. The physical scale and interpretation of high-bit values are unresolved. Calls: 023CE0. |
| 0x397F0 | 0x397FE | 1D | 5×1 | 0xC206 | — | Base term versus internal C206 | H | 2327C 2329C | Stock output is 250 raw; there is no evidence for the previous implied physical scale. Calls: 02360A. |
| 0x39808 | 0x39816 | 1D | 5×1 | 0xDC98 | — | Weight versus internal DC98 | H | 2327C 2329C | 10000 raw is unity in the subsequent multiply/divide. The input's physical meaning is unverified. Calls: 0236B0. |
| 0x39886 | 0x398B8 | 2D | 13×8 | 0xE08A | 0xC1CC | Driver demand: rpm and pedal position to fuel quantity [Titanium: Fuel during acceleration] | H | 25F98 25FB6 2605C 2615C 26192 261C2 26352 2637E 263AA | Pedal and fuel scales match diagnostics; the log does not validate every cell. Calls: 026766. |
| 0x39C94 | 0x39C9C | 1D | 2×1 | 0xE08A | — | 5100 rpm threshold curve in the 026B90 state machine | H | 26B90 26BA6 | Used in timed hysteresis logic. Not proved to be the main rev limiter. Calls: 027E2A,027E56,027EB8. |
| 0x39F6C | 0x39F7A | 1D | 5×1 | 0xDCC0 | — | State machine branch 1, CCE6 ≤ 3 | M | 26B90 26BA6 | Result to CCF4 in task 0x026B90; X is derived from the road-speed signal. The output units and interpretation of CCE6 are not confirmed. Calls: 0270C6. |
| 0x39F84 | 0x39F92 | 1D | 5×1 | 0xDCC0 | — | State machine branch 1, CCE6 = 4 | M | 26B90 26BA6 | Result to CCF4 in task 0x026B90; X is derived from the road-speed signal. The output units and interpretation of CCE6 are not confirmed. Calls: 0270DE. |
| 0x39F9C | 0x39FAA | 1D | 5×1 | 0xDCC0 | — | State machine branch 1, CCE6 = 5 | M | 26B90 26BA6 | Result to CCF4 in task 0x026B90; X is derived from the road-speed signal. The output units and interpretation of CCE6 are not confirmed. Calls: 0270F6. |
| 0x39FB4 | 0x39FC2 | 1D | 5×1 | 0xDCC0 | — | State machine branch 2, CCE6 ≤ 3 | M | 26B90 26BA6 | Result to CCF6 in task 0x026B90; X is derived from the road-speed signal. The output units and interpretation of CCE6 are not confirmed. Calls: 027450. |
| 0x39FCC | 0x39FDA | 1D | 5×1 | 0xDCC0 | — | State machine branch 2, CCE6 = 4 | M | 26B90 26BA6 | Result to CCF6 in task 0x026B90; X is derived from the road-speed signal. The output units and interpretation of CCE6 are not confirmed. Calls: 027468. |
| 0x39FE4 | 0x39FF2 | 1D | 5×1 | 0xDCC0 | — | State machine branch 2, CCE6 = 5 | M | 26B90 26BA6 | Result to CCF6 in task 0x026B90; X is derived from the road-speed signal. The output units and interpretation of CCE6 are not confirmed. Calls: 027480. |
| 0x39FFC | 0x3A018 | 2D | 5×5 | 0xDCC0 | 0xDCC2 | State machine branch 3, CCE6 ≤ 3 | M | 26B90 26BA6 | Result to CCF8 in task 0x026B90; X is derived from the road-speed signal. The output units and interpretation of CCE6 are not confirmed. Calls: 027714. |
| 0x3A04A | 0x3A066 | 2D | 5×5 | 0xDCC0 | 0xDCC2 | State machine branch 3, CCE6 = 4 | M | 26B90 26BA6 | Result to CCF8 in task 0x026B90; X is derived from the road-speed signal. The output units and interpretation of CCE6 are not confirmed. Calls: 027730. |
| 0x3A098 | 0x3A0B4 | 2D | 5×5 | 0xDCC0 | 0xDCC2 | State machine branch 3, CCE6 = 5 | M | 26B90 26BA6 | Result to CCF8 in task 0x026B90; X is derived from the road-speed signal. The output units and interpretation of CCE6 are not confirmed. Calls: 02774C. |
| 0x3A0E6 | 0x3A102 | 2D | 5×5 | 0xDCC0 | 0xDCC2 | State machine branch 4, CCE6 ≤ 3 | M | 26B90 26BA6 | Result to CCFA in task 0x026B90; X is derived from the road-speed signal. The output units and interpretation of CCE6 are not confirmed. Calls: 0279CC. |
| 0x3A134 | 0x3A150 | 2D | 5×5 | 0xDCC0 | 0xDCC2 | State machine branch 4, CCE6 = 4 | M | 26B90 26BA6 | Result to CCFA in task 0x026B90; X is derived from the road-speed signal. The output units and interpretation of CCE6 are not confirmed. Calls: 0279E8. |
| 0x3A182 | 0x3A19E | 2D | 5×5 | 0xDCC0 | 0xDCC2 | State machine branch 4, CCE6 = 5 | M | 26B90 26BA6 | Result to CCFA in task 0x026B90; X is derived from the road-speed signal. The output units and interpretation of CCE6 are not confirmed. Calls: 027A04. |
| 0x3A2CE | 0x3A308 | 2D | 13×12 | 0xE08A | 0xDD40 | EGR fresh-air mass setpoint: rpm × fuel quantity [Titanium: Phase of injection, incorrect label] | H | 1E772 1E78A | Feeds C2E4 and the EGR PI loop. Titanium's injection-phase label is wrong. Calls: 01E82E. |
| 0x3A4D4 | 0x3A4E0 | 1D | 4×1 | 0xC21E | — | Barometric EGR correction: additive or multiplicative by mode | H | 1E772 1E78A | Stock mode 1 adds the result in 0.1 mg/stroke; mode 2 uses raw /10000 as a multiplier. The display shows the stock mode. Calls: 01E8A6,01E8C6. |
| 0x3A528 | 0x3A538 | 2D | 2×2 | 0xE08A | 0xC004 | EGR setpoint multiplier versus rpm and C004 | H | 1E772 1E78A | Divisor 10000. The stock curve is neutral. Calls: 01E8E2. |
| 0x3A5D0 | 0x3A5F2 | 2D | 5×8 | 0xE08A | 0xC002 | Coolant-based addition to EGR air-mass target | H | 1E772 1E78A | Stock 0–545 mg/stroke. A higher fresh-air target is not proof that the valve physically closes. Calls: 01E90C. |
| 0x3A6C4 | 0x3A6D4 | 2D | 2×2 | 0xC220 | 0xC21E | Coefficient in the MAF fallback calculation | H | 15C84 | Inputs are manifold and atmospheric pressure; multiplies the C004 term before 0x3A6DC. Output is raw /10000, not mass. Calls: 015F2C. |
| 0x3A6DC | 0x3A6FC | 2D | 6×6 | 0xDD54 | 0xDD52 | Fallback estimate C218 | M | 15C84 | X is C004 or its scaled form, Y is manifold or atmospheric pressure depending on mode. C218 is not measured air mass. Calls: 015F82. |
| 0x3A744 | 0x3A754 | 2D | 2×2 | 0xC004 | 0xC21E | Air-mass correction multiplier versus C004 and C21E | H | 15C84 | Divisor 10000. Stock equals 1.0 everywhere; the raw Y knots are unusual and the log does not validate that range. Calls: 015E3A. |
| 0x3A75C | 0x3A778 | 1D | 12×1 | 0xDD50 | — | Signed MAF sensor characteristic | H | 15C84 | The output is averaged and converted using rpm; do not label the table values themselves mg/stroke. Calls: 015E00,015E10. |
| 0x3A7C4 | 0x3A7CC | 1D | 2×1 | 0xDD5A | — | EGR duty inversion: 100% minus input duty | H | 1EBB6 1EBD0 | Both axes of this conversion use raw /100 for duty. Some modes replace the inverted result. Calls: 01F004. |
| 0x3A7D0 | 0x3A7EC | 2D | 6×4 | 0xFC3A | 0xDD40 | Weight of boost-error correction to EGR target | H | 1E772 1E78A | The result is a /10000 coefficient. Zero throughout the stock table. Calls: 01E92C. |
| 0x3A81C | 0x3A844 | 2D | 9×7 | 0xFC3A | 0xFC36 | Reference pressure in the EGR correction branch | H | 1E772 1E78A | Feeds the boost deviation term before 0x3A8C2. Not the main boost target. Calls: 01E944. |
| 0x3A8C2 | 0x3A8CE | 1D | 4×1 | 0xDE14 | — | EGR fresh-air target correction versus signed pressure error | H | 1E772 1E78A | The result is weighted before adding it to the air-mass setpoint. Zero in stock. Calls: 01E9A8. |
| 0x3B3EC | 0x3B404 | 1D | 10×1 | 0xC002 | — | Coolant-dependent start-state parameter | L | 2574A 25B8A | Feeds CCB6/E224; stock 42 raw. The output unit is unresolved. Calls: 0257BE,025BA4. |
| 0x3B418 | 0x3B442 | 2D | 8×9 | 0xE08A | 0xC002 | Starting fuel quantity versus rpm and coolant | H | 257E4 257FC | An explicit cranking/start branch; stock fuel-unit scale /100. Calls: 025AF4. |
| 0x3B4D2 | 0x3B4DA | 1D | 2×1 | 0xC002 | — | Coolant-dependent rpm threshold in starting state machine | H | 257E4 257FC | Compared against rpm before CCA7 becomes 3. Stock 1000–1250 rpm. Calls: 0259DA. |
| 0x3B52E | 0x3B55A | 2D | 10×8 | 0xE08A | 0xC216 | Auxiliary smoke ceiling (ext) [Titanium: Injection ext] | H | 22240 22260 | The ext path can add only a positive difference, weighted by 0x3B926. Stock weight is zero. Calls: 022726. |
| 0x3B6F6 | 0x3B706 | 2D | 2×2 | 0xE08A | 0xC218 | Auxiliary smoke ceiling with invalid MAF | H | 22240 22260 | Y is fallback estimate C218, not measured air mass. Stock output is zero. Calls: 02273C. |
| 0x3B8BE | 0x3B8EA | 1D | 20×1 | 0xE08A | — | Auxiliary rpm-based fuel ceiling (ext) [Titanium: Torque limiter 1] | H | 22240 22260 | Not the main limiter. Its contribution uses the zero stock weight in 0x3B926. Calls: 022756. |
| 0x3B926 | 0x3B948 | 1D | 15×1 | 0xC2E0 | — | Weight of the positive ext correction to the fuel ceiling | H | 22240 22260 | Adds max(0, ext minus current limit) times raw /10000; not a symmetric blend. Stock zero. Calls: 0226E2. |
| 0x3B966 | 0x3B992 | 2D | 8×10 | 0xE08A | 0xC002 | Signed fuel-ceiling offset versus rpm and coolant | H | 22240 22260 | Added in the enabled rpm window. Calls: 022854. |
| 0x3BA44 | 0x3BA70 | 1D | 20×1 | 0xE08A | — | Main rpm-based fuel ceiling [Titanium: Torque limiter 2] | H | 22240 22260 | Combined with the smoke limiter; values are fuel quantity, not Nm. Calls: 0223EA. |
| 0x3BAAC | 0x3BAB8 | 1D | 4×1 | 0xE08A | — | Alternative rpm-based fuel ceiling in a fallback branch | H | 22240 22260 | Stock cells span 0–30 mg/stroke, not a constant 30. Calls: 0223D8. |
| 0x3BB14 | 0x3BB40 | 2D | 10×8 | 0xE08A | 0xC216 | Main smoke ceiling versus rpm and measured air mass [Titanium: Injection at part throttle] | H | 220EC 22240 22260 | Used in the valid-MAF branch. Calls: 0221D8,022304. |
| 0x3BC22 | 0x3BC32 | 2D | 2×2 | 0xE08A | 0xC218 | Backup smoke ceiling versus rpm and estimate C218 | H | 220EC 22240 22260 | The stock table returns 60 mg/stroke; this is not a command to inject 60 mg/stroke. Calls: 0221F4,02231E. |
| 0x3BC3A | 0x3BC5A | 2D | 6×6 | 0xDCA6 | 0xC2B0 | Coolant-based fuel ceiling versus corrected coolant temperature and road speed | H | 22240 22260 | Y is speed from C2B0 (/100 km/h). The code takes a minimum; it does not subtract the result. Calls: 0228E8. |
| 0x3BCB0 | 0x3BCD0 | 2D | 6×6 | 0xC006 | 0xC2B0 | C006-temperature fuel ceiling versus road speed | M | 22240 22260 | Y is C2B0 (/100 km/h). This is a ceiling. An oil-temperature interpretation of C006 is plausible, not proved by the bench log. Calls: 0228FC. |
| 0x3BD80 | 0x3BD92 | 1D | 7×1 | 0xE08A | — | RPM-dependent fallback fuel ceiling, branch 1 | H | 22240 22260 | Stock 0–30 mg/stroke; later logic selects the effective ceiling. Calls: 022AB2. |
| 0x3BDE8 | 0x3BDFA | 1D | 7×1 | 0xE08A | — | RPM-dependent fallback fuel ceiling, branch 2 | H | 22240 22260 | Selected in a different state; not a duplicate in the code. Calls: 022AA0. |
| 0x3BE50 | 0x3BE58 | 1D | 2×1 | 0xC21E | — | Barometric temperature offset for fuel protection | H | 22240 22260 | Output is a temperature difference in 0.1 K, not pressure. Zero in stock. Calls: 0228A4. |
| 0x3BE90 | 0x3BEA8 | 2D | 4×4 | 0xE08A | 0xFC36 | Weight of pump-temperature fuel derating | H | 22240 22260 | 4096 raw is unity. The table is a coefficient, not a quantity to subtract directly. Calls: 022344. |
| 0x3C21C | 0x3C238 | 2D | 5×5 | 0xC002 | 0xC004 | Base idle-speed target versus coolant and intake temperature | H | 35516 355B6 | Stock 800–1100 rpm. Bench logs show a 1000 rpm target with the engine stopped. Calls: 035562,035694,035712,03575C. |
| 0x3C292 | 0x3C29E | 1D | 4×1 | 0xC01A | — | Conditional lower bound for idle target versus C01A | M | 355B6 | The code takes max(base, result) in this branch. Stock 800 rpm is not added to the base. Calls: 03597C,035A10. |
| 0x3C2A6 | 0x3C2B8 | 1D | 7×1 | 0xC002 | — | Coolant-dependent transition value C2D0 | L | 24C98 24CB8 | Read again by task 0x34A34; physical output units are unresolved. Calls: 0255BC. |
| 0x3C2FA | 0x3C308 | 1D | 5×1 | 0xE034 | — | Conditional lower bound for idle target versus E034 | H | 355B6 | The controller compares this with the target in the C112=10000 branch. Stock zero. Calls: 035B50. |
| 0x3C3FC | 0x3C41E | 2D | 8×5 | 0xE08A | 0xDDC4 | Signed barometric learning correction versus rpm and DDC4 | M | 1F2AC 1F2C6 | Contributes to C21E; not a direct boost target correction. DDC4 is an rpm difference. Calls: 01F568. |
| 0x3C46E | 0x3C496 | 2D | 9×7 | 0xE08A | 0xDD94 | Base absolute boost-pressure target versus rpm and requested fuel [Titanium: Turbo pressure] | H | 160C4 160E4 | Y uses C1EC+C1D0; the final target has further corrections and a ceiling. Calls: 01614C. |
| 0x3C524 | 0x3C548 | 2D | 8×6 | 0xFC3A | 0xDD94 | Signed altitude offset to the boost target | H | 160C4 160E4 | Stock −350 to 0 mbar; the barometric weight is 0x3C5A8. Calls: 016164. |
| 0x3C5A8 | 0x3C5C0 | 1D | 10×1 | 0xC21E | — | Barometric weight for the altitude boost-target offset | H | 160C4 160E4 | Divisor 10000; stock reaches unity at low pressure and zero near 950 mbar. Calls: 016178. |
| 0x3C5D4 | 0x3C614 | 2D | 14×14 | 0xE08A | 0xC21E | Conditional boost target offset versus rpm and barometric pressure | H | 160C4 160E4 | Gated by flag 0x20 and weighted by C1D8/10000. Zero in stock. Calls: 01623E. |
| 0x3C79C | 0x3C7A4 | 1D | 2×1 | 0xC004 | — | Temperature multiplier for boost target | H | 160C4 160E4 | Divisor 10000; stock 1.0. Calls: 0161D2. |
| 0x3C7E0 | 0x3C806 | 2D | 8×7 | 0xE08A | 0xDD98 | Boost duty conversion: rpm × input duty to output duty | H | 1F6B8 1F6D8 | Y is CBB4 duty (/100), not fuel quantity. The result feeds C04C unless replaced by another command. Calls: 01FE86. |
| 0x3C876 | 0x3C8A2 | 2D | 10×8 | 0xE08A | 0xDDAA | Base boost-solenoid duty versus rpm and fuel | H | 1F6B8 1F6D8 | Stock 0–65%; not a fuel limiter. Calls: 01FA44. |
| 0x3CB54 | 0x3CB64 | 2D | 2×2 | 0xE08A | 0xFC36 | Base value for VP44 request channel 2 | H | 1854C 1856A | Feeds C212/C250. Physical output scale is not established. Calls: 0185E0. |
| 0x3CBA2 | 0x3CBB2 | 2D | 2×2 | 0xE08A | 0xFC36 | Addition to VP44 request channel 2 | H | 1854C 1856A | Weighted by 0x3CBF0. Stock zero. Calls: 0185F8. |
| 0x3CBF0 | 0x3CBFE | 1D | 5×1 | 0xC002 | — | Coolant weight for channel-2 correction | H | 1854C 1856A | The code divides by 1000, not 10000. Stock zero. Calls: 01860C. |
| 0x3CC08 | 0x3CC34 | 2D | 10×8 | 0xE08A | 0xC212 | Timing request offset versus rpm and channel 2 | H | 1854C 1856A | Y is the channel-2 term, not fuel. Stock zero. Calls: 018636. |
| 0x3CD00 | 0x3CD30 | 2D | 10×10 | 0xE08A | 0xFC36 | Base VP44 start-of-delivery request versus rpm and fuel | H | 1854C 1856A | Feeds C214/C252. A conversion of these raw table values to physical degrees has not been established. Calls: 01867C. |
| 0x3CDF8 | 0x3CE28 | 2D | 10×10 | 0xE08A | 0xC242 | Signed temperature correction to VP44 timing request | M | 1854C 1856A | The temperature-like source C242 comes from the pump controller; physical output angle remains unverified. Calls: 01864E. |
| 0x3CEFC | 0x3CF12 | 1D | 9×1 | 0xC20C | — | Coolant weight for the timing correction 0x3CFA4 | H | 2C544 2C55A | Stock branch uses C104, which is coolant or a substituted value. Divisor 10000. Calls: 02C636,02C65A. |
| 0x3CF50 | 0x3CF58 | 1D | 2×1 | 0xC21E | — | Barometric weight for timing correction 0x3D09C | H | 2C544 2C55A | Stock branch reads C21E. The alternate configuration selects C004. Divisor 10000. Calls: 02C71A,02C72C. |
| 0x3CFA4 | 0x3CFD4 | 2D | 10×10 | 0xE08A | 0xFC36 | Signed, temperature-weighted timing correction | H | 2C544 2C55A | Contains positive and negative values; a start-only role is not established. The input has an alternate mode. Calls: 02C628,02C64A. |
| 0x3D09C | 0x3D0BA | 2D | 4×7 | 0xE08A | 0xFC36 | Altitude-dependent timing correction | H | 2C544 2C55A | Weighted by 0x3CF50; physical units for the output are not established. Calls: 02C6EA,02C6FE. |
| 0x3D102 | 0x3D112 | 2D | 2×2 | 0xE08A | 0xC20C | Upper ceiling for the summed timing corrections | H | 2C544 2C55A | Stock 1600 raw. Do not infer 16 physical degrees from the table alone. Calls: 02C8AC. |
| 0x3D1AA | 0x3D1BA | 2D | 2×2 | 0xE08A | 0xFC36 | Additional timing correction, selector C0D7 = 2 | H | 2C544 | Pointer 0x38DD6 through RAM CD1E; stock 1500 raw. The Y source depends on configuration. Calls: 02C6A2,02C6B6. |
| 0x3D1C2 | 0x3D1D2 | 2D | 2×2 | 0xE08A | 0xFC36 | Additional timing correction, selector C0D7 = 3 | H | 2C544 | Pointer 0x38DD8 through RAM CD1E; stock 1500 raw. The Y source depends on configuration. Calls: 02C6A2,02C6B6. |
| 0x3D1DA | 0x3D21E | 2D | 15×15 | 0xE08A | 0xFC36 | Additional timing correction, other nonzero selectors | H | 2C544 | Pointer 0x38DD4 through RAM CD1E. Signed stock output −200…1300 raw; angle scale unverified. Calls: 02C6A2,02C6B6. |
| 0x3D3E0 | 0x3D3FC | 2D | 6×4 | 0xFC3A | 0xFC36 | Additional timing correction A, weighted by 0x3D478 | M | 2C544 2C55A | Stock table and weight are both zero. Calls: 02C77A. |
| 0x3D42C | 0x3D448 | 2D | 6×4 | 0xFC3A | 0xC1EC | Additional timing correction B, weighted by 0x3D48C | M | 2C544 2C55A | Stock table and weight are both zero. Calls: 02C828. |
| 0x3D478 | 0x3D484 | 1D | 4×1 | 0xDE30 | — | Weight for timing table 0x3D3E0 | H | 2C544 2C55A | Signed internal X signal CD22; output divisor 10000. Stock zero. Calls: 02C7E0. |
| 0x3D48C | 0x3D498 | 1D | 4×1 | 0xDE3A | — | Weight for timing table 0x3D42C | H | 2C544 2C55A | Signed internal X signal CD22 in the second branch; output divisor 10000. Stock zero. Calls: 02C864. |
| 0x3D720 | 0x3D72C | 1D | 4×1 | 0xC002 | — | Coolant-dependent glow-state time threshold | L | 36AAC 36ABE | Compared against elapsed time. The exact stage and time tick are unverified. Calls: 036E00. |
| 0x3D774 | 0x3D78C | 1D | 10×1 | 0xC002 | — | Coolant-dependent time threshold in another glow branch | L | 36AAC 36ABE | Result compared against elapsed time; not a universal glow duration. Calls: 036E54. |
| 0x3D7A0 | 0x3D7B4 | 2D | 2×4 | 0xC01A | 0xC002 | Glow-state time threshold D9DA | M | 36AAC 36ABE | X is C01A or C00A by branch. A single physical X unit is not established. Calls: 036B88,036B9E,036BF0,036C06. |
| 0x3D7C4 | 0x3D7D4 | 2D | 2×2 | 0xE08A | 0xFC36 | Glow-state condition versus rpm and FC36 | M | 36AAC 36ABE | Used as a logical condition, not a timer or duty. Stock zero. Calls: 0371E8. |
| 0x3D7DC | 0x3D804 | 2D | 8×8 | 0xC004 | 0xC002 | Glow-state condition versus C004 and coolant | H | 36AAC 36ABE | Result controls a D9D2 flag, not duration. Stock zero. Calls: 036F72. |
| 0x3D884 | 0x3D8AC | 2D | 8×8 | 0xE08A | 0xFC36 | Glow-state condition versus rpm and C20A | M | 36AAC 36ABE | Y is C20A, not a direct FC36 load. Result controls a D9D2 flag. Stock zero. Calls: 036F8C. |
| 0x3D936 | 0x3D956 | 2D | 6×6 | 0xE08A | 0xFC36 | Swirl-solenoid duty command versus rpm and fuel | M | 15ADC | Stock commands are 0 and 65%. The diagnostic channel and C050 code path identify the command; polarity and flap travel were not measured. Other branches can replace it. Calls: 015B3C. |
| 0x3DA70 | 0x3DA7E | 1D | 5×1 | 0xC002 | — | Coolant-dependent condition in C2B6 state machine | M | 24012 24028 | Checks CC74 for zero and branches with a coolant threshold. Output units unresolved. Calls: 024554. |
| 0x3DA88 | 0x3DA96 | 1D | 5×1 | 0xC002 | — | Normalized coolant curve in task 0x352xx | L | 35112 35124 3513E | 0–10000 raw to C0F2/DDD6. No confirmed connection to the physical fan. Calls: 03538E. |
| 0x3DAE0 | 0x3DB00 | 2D | 6×6 | 0xFC3A | 0xFC36 | Enable window for boost-deviation diagnosis | H | 1F6B8 1F6D8 | 0/1024 gate with additional conditions. Not a pressure limit. Calls: 01F782. |
| 0x3DB48 | 0x3DB68 | 2D | 6×6 | 0xFC3A | 0xFC36 | Enable window for EGR air-mass deviation diagnosis (P0400) | H | 1EBB6 1EBD0 | In this task FC6A carries rpm and FC68 holds fuel quantity. Output is a diagnostic gate. Calls: 01ED2A. |
| 0x3DBEC | 0x3DC04 | 2D | 4×4 | 0xFC3A | 0xFC36 | RPM/load gate for diagnostic task 0x336xx | L | 33294 332A6 332C0 | A result of at least 1024 sets bit 0x100 of the gate mask. It does not identify a DTC by itself. Calls: 0336A8. |
| 0x3DC70 | 0x3DC78 | 1D | 2×1 | 0xDC26 | — | Internal characteristic CBDE to CBE0 | L | 20000 20004 | Used before a fixed subtraction and a write to the F400 window. Physical scale and high-bit behavior are unresolved. Calls: 02037C,020524. |
| 0x3DDBA | 0x3DDCE | 1D | 8×1 | 0xC004 | — | Temperature threshold curve for task 0x373xx | H | 373B4 373C6 373E0 | Used to construct a threshold for a coolant comparison; not a substitute sensor reading. Calls: 0374D2. |

## Scalar entries in the editor

| Address | Role | Evidence / limits |
|---|---|---|
| 0x3A680 | Upper EGR air-mass deviation threshold (P0400) | Stock +75 mg/stroke; path 1E, bit 4. |
| 0x3A682 | Lower EGR air-mass deviation threshold (P0400) | Stock −75 mg/stroke; path 1E, bit 5. |
| 0x3A68A | Upper rpm threshold for EGR mode 9 | Stock upper/lower thresholds are 3600/3500 rpm. A zero threshold does not guarantee mechanical closure in every mode. |
| 0x3A698 | Substitute EGR duty for a group of modes | Stock 1%. Modes 1 and 10 have separate substitutions; the bench logged a 3% command. |
| 0x3AFEE | P0400 diagnostic enable flag | Path 1E fault header. Does not switch off EGR control. |
| 0x3B0FE | P1125 diagnostic enable flag | Path 1D fault header. Does not switch off boost control. |
| 0x3B510 | Fault-source mask for fallback fuel limiting | Bits 14 and 15 are formed from aggregated fault states, not individual DTC flags or regulator switches. |
| 0x3C3AA | Normal boost target ceiling, absolute pressure | Stock 2100 mbar. Limits requested pressure, not actual manifold pressure. |
| 0x3C3B2 | Fallback boost duty before output conversion | Stock 30%. The bench log confirms the reported command, not valve position. |
| 0x3C3B4 | Underboost threshold: target minus actual > +250 mbar | Path 1D, bit 4 (P1125); only when monitoring is enabled. |
| 0x3C3B6 | Overboost threshold: target minus actual < −150 mbar | Path 1D, bit 5 (P1125); only when monitoring is enabled. |
| 0x3C3F2 | Upper boost duty bound before addition of P | Used by pointer 0x39002; stock 65%. Not the post-P limit. |
| 0x3C3F6 | Upper boost duty bound after addition of P | Used by pointer 0x39004 at 0x01FD72. Stock 65%; applied before output table 0x3C7E0. |
