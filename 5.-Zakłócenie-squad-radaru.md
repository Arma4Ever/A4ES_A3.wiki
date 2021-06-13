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