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

