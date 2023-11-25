# 🥕 Custom Property: Root

In al mijn projecten maak ik gebruik van een ```:root```, hiermee kan ik bepaalde waardes een naam geven en deze als variabel gebruiken in nijn CSS. Tot nu toe gebruik ik de ```:root``` alleen voor kleurcodes. Hieronder zie je een voorbeeld!

```css
:root {
  --white: #ffffff;
  --grey: #dfe4e5;
  --mint: #d4e9db;
  --green: #46aa64;
  --darkgreen: #379453;
  --navy: #0a3250;
  --black: #000000;
}
```

Ook gebruik ik in verband met toegankelijkheid een media query waarin ik indien nodig bepaalde variabelen aanpas, zodat er een extra groot en duidelijk kleurcontrast ontstaat. Hiereonder zie je een voorbeeld.

```css
@media (prefers-contrast: more) {
  :root {
    --green: #135c29;
  }
}
```

# 🅰️ Custom Property: Font

Ook gebruik ik de ```font``` property om in 1 line code zo goed als alle properties van het font aan te duiden. Je kunt met deze property de volgende dingen declaren:

* font-weight: normal
* font-stretch: normal
* font-style: normal
* font-size: 16px
* line-height 1.5
* font-family: 'AvantGardeGothicMedium'

```css
  font: normal normal normal 16px/1.5 "AvantGardeGothicMedium";
```

