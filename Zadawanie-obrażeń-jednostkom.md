[https://github.com/acemod/ACE3/blob/master/addons/medical/functions/fnc_addDamageToUnit.sqf](https://github.com/acemod/ACE3/blob/master/addons/medical/functions/fnc_addDamageToUnit.sqf)
### **Lokalność:** 

_Efekt globalny_

### **Opis:** 

Funkcja zadaje wybrany rodzaj obrażeń postaci

### **Syntax:** 

`[_object, _damage, _bodyPart, _damageType] call ace_medical_fnc_addDamageToUnit `
 

### **Parametry:**

> __object - jednostka, która otrzyma obrażenia. _OBIEKT_

> __damage_ - wartość obrażeń, która zostanie zadana._LICZBA_

> __bodyPart_ - część ciała ("Head","body","hand_l","hand_r","leg_l","leg_r") _STRING_

> __damageType_ - rodzaj obrażeń ("backblast", "bullet", "explosive", "falling", "grenade", "ropeburn", "shell", "stab", "vehiclecrash") _STRING_


### **Wartość zwracana:**

Czy udało zadać obrażenia? _BOOLEAN (true/false)_

### **Przykład:**

_Zadanie obrażeń od ukłucia o wartości 0.25 w losową część ciała AIkowi o nazwie "bob" _

`[bob, 0.25, (selectRandom ["Head","body","hand_l","hand_r","leg_l","leg_r"]), "stab"] call ace_medical_fnc_addDamageToUnit; `