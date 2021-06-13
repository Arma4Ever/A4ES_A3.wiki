# 1. Chowanie HUDu
 
[https://github.com/SzwedzikPL/A3CS/blob/master/addons/ui/functions/fnc_toggleScreenshotMode.sqf](https://github.com/SzwedzikPL/A3CS/blob/master/addons/ui/functions/fnc_toggleScreenshotMode.sqf)
### **Lokalność:** 
 
_Efekt lokalny_
 
### **Opis:** 
 
Funkcja przełącza tryb fotograficzny (chowanie HUDa).
 
### **Syntax:** 
 
`[_hint] call a3cs_ui_fnc_toggleScreenshotMode; `
 
 
### **Parametry:**
 
> __hint_ -  wyświetlanie hinta przy zmianie trybu _BOOLEAN (true/false)_
 
### **Wartość zwracana:**
 
Brak
 
### **Przykład:**
 
_Brak wyświetlanego hinta przy zmianie trybu_
 
`[false] call a3cs_ui_fnc_toggleScreenshotMode; `
 
# 2. Losowa pozycja w obszarze
 
[https://github.com/SzwedzikPL/A3CS/blob/master/addons/common/functions/fnc_getAreaRandomPos.sqf](https://github.com/SzwedzikPL/A3CS/blob/master/addons/common/functions/fnc_getAreaRandomPos.sqf)
### **Lokalność:** 
 
_Efekt lokalny_
 
### **Opis:** 
 
Funkcja zwraca losową pozycję w obszarze.
 
### **Syntax:** 
 
`[getPos _centrum, _x, _y, _kat, _isRectangle] call a3cs_common_fnc_getAreaRandomPos; `
 
 
### **Parametry:**
 
> __centrum_ - obiekt/jednostka, która będzie centrum obszaru. _OBIEKT_
 
> __x_ - długość obszaru na osi x. _LICZBA_
 
> __y_ - długość obszaru na osi y. _LICZBA_
 
> __kat_ - kąt, o który ma być obrócony wygenerowana pozycja. _LICZBA_
 
> __isRectangle_ - czy obszar, w którym generowana jest pozycja ma mieć kształt prostokąta (true), czy elipsy (false). _BOOLEAN (true/false)_
 
### **Wartość zwracana:**
 
Array w formacie: 
 
> [pozycja x, pozycja y, 0]
 
### **Przykład:**
 
_Pozycja w promieniu do 200m od gracza_
 
`[getPos player, 200, 200, 0, false] call a3cs_common_fnc_getAreaRandomPos; `
 
# 3. Nick oraz stopień gracza
 
[https://github.com/SzwedzikPL/A3CS/blob/master/addons/nametags/functions/fnc_getUnitData.sqf](https://github.com/SzwedzikPL/A3CS/blob/master/addons/nametags/functions/fnc_getUnitData.sqf)
 
### **Lokalność:** 
 
_Efekt lokalny_
 
### **Opis:** 
 
Funkcja zwraca nick, stopień oraz kolor grupy jednostki.
 
### **Syntax:** 
 
`[_jednostka, _kolorGrupy] call a3cs_nametags_fnc_getUnitData; `
 
 
### **Parametry:**
 
> __jednostka_ - jednostka AI/gracz. _OBIEKT_
 
> __kolorGrupy_ -  pobranie koloru wyświetlanego na squad radarze. _BOOLEAN (true/false)_
 
### **Wartość zwracana:**
 
Array w formacie: 
 
> [Jednostka, "Imię", "Stopień", "Ścieżka do pliku graficznego stopnia", Kolor Grupy]
 
### **Przykład:**
 
`_unitData = [player, false] call a3cs_nametags_fnc_getUnitData;`
 
`_nick = _unitData #1;`
 
`_stopien = _unitData #2;`
 
`_kolorGrupy = _unitData #4`
 
# 4. Zakłócanie radaru
 
[https://github.com/SzwedzikPL/A3CS/blob/master/addons/api/functions/fnc_jamSquadRadar.sqf](https://github.com/SzwedzikPL/A3CS/blob/master/addons/api/functions/fnc_jamSquadRadar.sqf)
 
### **Lokalność:** 
 
_Efekt zależny od ustawień_
 
### **Opis:** 
 
Zakłóca radar i listę członków drużyny.
 
### **Syntax:** 
 
`[_unit, _jamRadar, _jamMemberlist, _animate, _isGlobal] call a3cs_fnc_jamSquadRadar; `
 
 
### **Parametry:**
 
> __unit_ - lista jednostek których radar chcemy zakłócać _ARRAY_
 
> __jamRadar_ - czy radar (tarcza radaru) ma być zakłócana (opcjonalny, domyślnie: true) _BOOLEAN (true/false)_
 
> __jamMemberlist_ - czy lista członków drużyny ma być zakłócana (opcjonalny, domyślnie: true) _BOOLEAN (true/false)_
 
> __animate_ - czy przejście w tryb zakłócania ma być animowane (opcjonalny, domyślnie: true) _BOOLEAN (true/false)_
 
> __isGlobal_ - czy efekt tej funkcji ma być transmitowany przez sieć (opcjonalny, domyślnie: true) _BOOLEAN (true/false)_
 
 
      INFO: jeśli efekt działania funkcji nie jest globalny (_isGlobal = false) funkcja musi być
      wykonana na komputerze gracza którego dotyczy. Dodatkowo jeśli efekt nie jest globalny
      informacja o zakłócaniu nie będzie dostępna dla graczy dołączających w trakcie gry (JIP)
      więc sam musisz zadbać o obsługę takiego przypadku jeśli zdecydujesz się na taki wariant.
      Warto nadmienić również, że jeśli efekt działania nie jest globalny funkcja jest dużo
      lżejsza w grze multiplayer gdyż żadne dane nie są transmitowane sieciowo!
 
### **Wartość zwracana:**
 
Brak
 
### **Przykład:**
 
Zakłóca radar i listę członków drużyny wszystkim graczom na serwerze globalnie
 
`[playableUnits] call A3CS_fnc_jamSquadRadar;`
 
Zakłóca radar i listę członków drużyny lokalnie (np. część initu misji lub triggera)
 
`[[player], true, true, true, false] call A3CS_fnc_jamSquadRadar;`