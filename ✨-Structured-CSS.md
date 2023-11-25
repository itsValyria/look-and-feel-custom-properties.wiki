Ik gebruik in nagenoeg al mijn projecten [BEM](https://getbem.com/introduction/) benaming. Dit betekent dat ik begin met een block, bijvoorbeeld ```header```, volg met een element zoals bijvoorbeeld ```nav``` en indien nodig nog een modifier toevoeg, zoals bijvoorbeeld ```visible```.

Hieronder zie je een stukje code wat uit mijn project voor de Hallen komt. Dit stukje zorgt ervoor dat wanneer je op een bepaald knopje klikt, de navigation visible wordt doordat de ```max-width``` van ```0``` naar ```20vh``` gaat. Hier maak ik gebruik van BEM benaming!

```css
.header__nav {
  display: flex;
  width: 100%;
  flex-direction: column;
  text-align: center;
  max-height: 0;
  transition: max-height .3s ease-in-out;
}

.header__nav--visible {
  max-height: 20vh;
}
```