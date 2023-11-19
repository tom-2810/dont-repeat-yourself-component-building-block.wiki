# Toegankelijkheid

De bread-crumbs zijn toegankelijk aangezien ze geen JS vereisen, CSS-only zijn en opgebouwd zijn uit semantische html elementen. Een breadcrumb is eigenlijk een lijst `<ul>` met items `<li>`, met daarin de link `<a>`.

# Responsive design

De navigatie was nog niet responsive voor mobiel. De bread-crumbs klappen nu een rij naar beneden, zodra het scherm te smal wordt. Hierdoor kunnen de bread-crumbs weer volledige breedte van het scherm pakken en blijven ze goed leesbaar in gebruik.

# Performance

De navigatie maakt gebruik van de SSR van via SvelteKit, dus er zou geen JS bij komen kijken, tenzij de CSR aanslaat. Dan verwisselt de browser door middel van JS de navigatie en andere componenten, wat voor een snelle(re) gebruikerservaring zorgt. Maar in eerste instantie is er geen client-side JS nodig. Ook de subtiele uitklap animatie is CSS.

# Lighthouse

<img width="520" alt="Screenshot 2023-11-19 at 21 18 58" src="https://github.com/tom-2810/dont-repeat-yourself-component-building-block/assets/112861614/cc30ac20-f662-4ae1-a354-f04715593783">