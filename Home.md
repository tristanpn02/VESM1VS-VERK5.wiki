## 5.1 Rafþéttar (Capacitor)
**Hver er munurinn á rafhlöðu og rafþétti?**
- Rafhlöður halda rafmagni með efnahvarfi á meðan að rafþéttar halda rafmagni með sínu rafsviði (electric field)
- Rafhlöður geta haldið meiri rafmagni í langan tíma en gefur rafmagnið út á hægum hraða, en rafþéttar heldur minna af rafmagni en gefur út á talsvert meiri hraða.

## 5.2 Servo Motors
**Afhverju er heppilegt að nota rafþéttir með servo motor?**
- Með því að nota rafþétti, tekur servo motor orku byggt upp frá rafþéttinn og frá arduinoinu (meiri orka fyrir servo motor).

**Hvað snýst servo motor margar gráður þegar hár púls (pulse) varir í 1.5 millisekúndur?**
- Servo mótorinn snýst í 90 gráður ef að púlsinn varir í 1.5ms, en þetta getur verið öðruvísi eftir mismunandi mótora.

**Í [Controlling Servo with Potentiometer](https://lastminuteengineers.com/servo-motor-arduino-tutorial/#controlling-servo-with-a-potentiometer) er `map` fallið notað. Útskýrðu hvernig fallið virkar og vhað allar (5) inntaksbreyturnar þýða.**
- `map` fallið er notað til þess að breyta tölu miðað við range milli talna (min/max) yfir í annað range, eins og t.d. fyrir gráður: `map(100, 0, 1023, 0, 180)`, þetta þýðir að við breytum `100` tölunni sem að er upprunalega í range á milli `0` til `1023` yfir í tölu skalað niður í range milli `0` til `180`.
- 1. Talan sem að þú vilt breyta
  2. Minnsta talan á upprunalega range
  3. Hæsta talan á upprunalega range
  4. Minnsta talan á nýja range
  5. Hæsta talan á nýja range

## 5.3 Skrefamótor (stepper motors)
**Hvernig er skrefamótor ólíkur hefðbundnum DC mótor?**
- Í skrefamótorar eru seglar inní skrefamótorinn sem að eru togaðir af koparspólur (vanalega) sem að geta verið stjórnaðir með microcontroller eða hringrás.
- Skrefmótorar eru líka hægari og háværi en DC mótorar en eru mikið nákvæmari.

**Í [myndbandinu](https://youtu.be/bkqoKWP4Oy4) er talað um að skrefamótorar séu t.d. notaðir í 3d prentara, nefndu tvö önnur dæmi þar sem skrefamótorar nýtast betur en aðrar gerðir mótora.**
- Fókus og stjórnun á myndavélum.
- Prentara fyrir skýrar myndir.