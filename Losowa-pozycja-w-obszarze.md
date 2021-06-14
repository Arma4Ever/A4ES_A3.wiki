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