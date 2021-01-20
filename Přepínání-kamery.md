V projektu mohou být 2 kamery (současně máme pouze TopDown)<br/>
Hlavní je tzv. Top Down view, tedy pohled ze shora a druhá kamera je klasický pohled z první osoby.

![top down](https://github.com/EvaKozakova26/DaE/blob/dev/resources/top_down_view.PNG "Top Down View")
![fp](https://github.com/EvaKozakova26/DaE/blob/dev/resources/fp_view.PNG "First Person View")

### Jak nastavit kamery
Je potřeba jít do editačního módu naší postavy (TopDownCharacter), tedy WorldOutliner -> TopDownCharacter -> Edit TopDownCharacter</b>
![fp viewport](https://github.com/EvaKozakova26/DaE/blob/dev/resources/fps_viewport.PNG "Edit camera")

Tady jsou důležité 3 kroky pro nastvení First Person Camery:
 * Přidat novou komponentu kamery a vložit ji do Meshe
 * V Socket -> Parent Socket nastavit *head* (kamera je teď podřízená hlavě)
 * Pomocí translace a rotace umístit kameru jako z pohledu první osoby
 
Top Down View Camera je defaultně nastavená v šabloně, ale není problém ji podobných způsobem změnit
![fp viewport](https://github.com/EvaKozakova26/DaE/blob/dev/resources/all_cameras.PNG "Edit camera")

### Přepínání mezi kamerami
Typicky se přepínání kamery realizuje pomocí tlačítka, je tedy potřeba nastavit reakci na stisk tlačítka:
 * Edit -> Project Settings -> Editor -> Input
![fp viewport](https://github.com/EvaKozakova26/DaE/blob/dev/resources/inputs.PNG "Toggle camera inputs")
 * Vstup pojmenujeme tak, aby bylo jasné, k čemu slouží, tedy *Toggle_Perspective*
 * A nastavíme tlačítko **V** (typické pro změnu kamery)
 
Teď stačí pomocí blueprintů "naprogramovat" samotné přepínání:
![fp viewport](https://github.com/EvaKozakova26/DaE/blob/dev/resources/switch_cameras_bp.PNG "Switching cameras blueprints")
Trocha vysvětlení:</b>
 * **InputAction Toggle_Perspective** je reference na input, který jsme definovali v předchozím kroku
 * **First Person Camera, Camera 1** jsou reference na kamery ze scény
 * **FlipFlop** je funkce, která reaguje na opakované přepínání tlačítka (definované v *Toggle_Perspective*)
 * **SetActive** nastavuje danou komponentu (kameru) jako aktivní v reakci na stisk tlačítka přes *FlipFlop* funkci 

