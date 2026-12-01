# Karton naloga – kompaktna tabela

Theme component (forum.robot.ba, ID 57). Blazor aplikacija objavljuje karton naloga (odbijenice) u kategoriju 183
kao tabelu umotanu u `[wrap=karton-naloga]` (renderuje se kao `<div class="d-wrap" data-wrap="karton-naloga">`).

Komponenta samo CSS-om drži tabelu u jednom redu (`nowrap`), a prvu i zadnju kolonu skraćuje na 220 px s tri tačke.
Puni tekst se vidi u "View Table" modalu, koji se renderuje bez `.d-wrap` pretka pa pravila tamo ne važe.

Ne mijenjati selektore bez dogovora s vlasnikom foruma.
