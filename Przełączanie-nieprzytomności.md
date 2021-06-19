[https://github.com/acemod/ACE3/blob/master/addons/medical/functions/fnc_setUnconscious.sqf](https://github.com/acemod/ACE3/blob/master/addons/medical/functions/fnc_setUnconscious.sqf)
### **Lokalność:** 

_Efekt globalny_

### **Opis:** 

Funkcja przełącza nieprzytomność AI/Gracza.

### **Syntax:** 

`[_object, _state, _minTime, _forceWakeup] call ace_medical_fnc_setUnconscious; `
 

### **Parametry:**

> __object - jednostka, której nieprzytomność będzie przełączana. _OBIEKT_

> __state_ - stan nieprzytomności, true - nieprzytomny. _BOOLEAN (true/false)_

> __minTime_ - minimalny czas trwania nieprzytomności. _LICZBA_

> __forceWakeup_ - wymuś wybudzenie po zadanym czasie jeżeli jednostka jest ustabilizowana. _BOOLEAN (true/false)_


### **Wartość zwracana:**

Czy udało zmienić się stan? _BOOLEAN (true/false)_

### **Przykład:**

_Przełączenie nieprzytomności na czas 10 sekund_

`[bob, true, 10, true] call ace_medical_fnc_setUnconscious; `