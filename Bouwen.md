# Bread-crumbs

Ik heb geprobeerd om de bread-crumbs op te splitsen en dus eigenlijk maar 1 bread-crumb component te maken. Maar de bread-crumbs waren in eerste instantie op maat gemaakt voor zowel de partner lijst als de url lijst van die specifieke partner. Dus de partners titel zat achter `partner.titel`, terwijl de gebruikte titel in de lijst voor de urls achter `website.slug` zitten. Dit zorgt voor problemen binnen het component, aangezien de benodigde data telkens ergens anders vandaan gehaald moet worden. Om dit op te lossen heb ik gebruik gemaakt van de geïmporteerde Svelte componenten. Zo wilde ik een String meegeven die de juiste object key mee zou geven:

```js
<BreadCrumb items={partners.websites} title={"titel"} />
<BreadCrumb items={websites.urls} title={"slug"} />
```

Op zich een handige manier om de bread-crumbs in te stellen, maar verder in het proces stuitte ik op steeds meer problemen. De link van de url bread-crumb moet namelijk ook de url van de bijbehorende partner bevatten. Daar had ik dan weer een `root_link` voor gemaakt en met `item[title]` kon ik dan de juiste key ophalen. Terwijl ik hiermee bezig was merkte ik dat het instellen van het component, dus bijvoorbeeld met `title={"titel"}` best ingewikkeld kan worden. En aangezien Vervoerregio Amsterdam niet meer dan twee bread-crumbs, namelijk partner-url nodig heeft, stapte ik over op een andere manier.

De bread-crumbs kunnen namelijk prima in één component. Het bread-crumbs-component. Dit maakt de dev-experience ook beter en de code blijft er opgeruimd door.

Ik heb gebruik gemaakt van semantische elementen, zoals `<ul>` en `<a>` elementen. Er is geen client-side JavaScript nodig voor de volledige functionaliteit, wat de performance natuurlijk ten gunste komt. De logica die de dynamische bread-crumbs mogelijk maakt kan op zowel de client (voor een fijne UX), maar ook op de server gedraaid worden. Dan herlaad de browser gewoon en update de content. 
Daarnaast zijn de bread-crumbs toegankelijk met de tab-toets.

https://github.com/tom-2810/dont-repeat-yourself-component-building-block/assets/112861614/e9118201-cd3d-4227-b255-a4ef7a459402

Voor de tweede bread-crumb die voor de urls van één bepaalde partner is, is er een if-statement. Deze checkt of er websites opgehaald zijn, oftewel wanneer er een partner geselecteerd is en urls onder zich heeft. Pas dan word deze bread-crumb getoond, dit bevordert de "flow" 🫠

```js
{#if websites}
```
https://github.com/tom-2810/dont-repeat-yourself-component-building-block/blob/dfd108d5e3044aa45aa88e92c196d9b89500ec82/src/lib/components/bread-crumbs.svelte#L46-L69

Met reactive variables kan ik de geselecteerde items updaten door ze uit de url te halen. Door ze reactive te maken veranderen ze ook zonder een reload. En met short-hand if-statements hou ik de code overzichtelijk.

```js
$: selectedPartner = params.websiteUID
   ? partners.websites.find(({ slug }) => slug === params.websiteUID)
   : "";
$: selectedUrl = params.urlUID ? params.urlUID : "";
```

# Responsive design

In tegenstelling tot de originele versie van de header/bread-crumbs heb ik ze nu wel responsive gemaakt qua schermformaat. Bij de ontwerpfase heb ik dit al omschreven en dit heb ik ook gebouwd met media queries. Ik heb niet gekozen voor een container query, aangezien Svelte toch al scoped is en ik verander meerdere classes per scherm breedte.

https://github.com/tom-2810/dont-repeat-yourself-component-building-block/assets/112861614/866f5c78-7cb7-4622-8c4a-507cffceb465

```css
@media only screen and (max-width: 990px) {
		.bread-crumbs {
			grid-row: 2;
			grid-column: span 2;
		}
		
		.bread-crumbs .dropdown {
			width: 100%;
			min-width: min-content;
		}
		.bread-crumbs .dropdown ul {
			width: 100%;
		}
	}
	@media only screen and (max-width: 560px) {
		.bread-crumbs {
			display: flex;
			flex-direction: column;
		}
		.seperator {
			display: none;
		}
		button {
			box-shadow: none;
		}
		ul {
			transition: 0s;
			position: relative;
		}
	}
```
https://github.com/tom-2810/dont-repeat-yourself-component-building-block/blob/dfd108d5e3044aa45aa88e92c196d9b89500ec82/src/lib/components/bread-crumbs.svelte#L188C2-L217C3

```css
        @media only screen and (max-width: 990px) {
                nav {
                        display: grid;
                        grid-template-rows: auto;
                        gap: 0.4rem;
                }
                nav > a,
                .options {
                        grid-row: 1;
                }
        }
```
https://github.com/tom-2810/dont-repeat-yourself-component-building-block/blob/dfd108d5e3044aa45aa88e92c196d9b89500ec82/src/lib/components/header.svelte#L63-L73

Daarnaast heb ik meteen de heading onder handen genomen. Dit was namelijk voornamelijk de boosdoener, wat de header niet-responsive maakte. De titel was vaak te groot. Hiervoor heb ik de css `clamp()` functie gebruikt. Door een minimale font-size waarde en maximale mee te geven, heb ik de daadwerkelijke tekst responsive gemaakt en dus niet de container. Ook pas ik de padding aan, naarmate het scherm formaat veranderd.

De heading titel.

```css
h1 {
   font-size: clamp(1.3rem, 4vw, 3.8rem);
}
```
https://github.com/tom-2810/dont-repeat-yourself-component-building-block/blob/dfd108d5e3044aa45aa88e92c196d9b89500ec82/src/lib/components/heading.svelte#L58C2-L60C3

En de padding van de heading container.
```css
section {
   padding: clamp(1em, 6vw, 2em);
}
```
https://github.com/tom-2810/dont-repeat-yourself-component-building-block/blob/dfd108d5e3044aa45aa88e92c196d9b89500ec82/src/lib/components/heading.svelte#L46

# Meta data

Dynamische meta data die de pagina beschrijft.

```js
<svelte:head>
	{#if heading.url}
		<title>Toolboard {heading.titel} {heading.url}</title>
		<meta
			name="description"
			content="Toolboard met overzicht van alle principes voor url: {heading.url}. Van partner: {heading.titel}."
		/>
	{:else if heading.homepage}
		<title>Urls van {heading.titel}</title>
		<meta
			name="description"
			content="Overzicht van alle urls van partner: {heading.titel}."
		/>
	{:else}
		<title>Partneroverzicht</title>
		<meta
			name="description"
			content="Overzicht van alle Vervoerregio Amsterdam partners."
		/>
	{/if}
</svelte:head>
```

# Dynamische heading

Door parameters mee te geven met het Heading component is de heading ook dynamisch. Per route kan ik deze aangeven en daarmee de heading aanmaken. 

```js
$: heading = {
   titel: data.websitesData.website.titel,
   homepage: data.urlData.url.url,
   url: data.urlData.url.slug,
};
```
https://github.com/tom-2810/dont-repeat-yourself-component-building-block/blob/dfd108d5e3044aa45aa88e92c196d9b89500ec82/src/routes/%5BwebsiteUID%5D/%5BurlUID%5D/%2Bpage.svelte#L8C3-L12

```html
<Heading {heading} />
```
https://github.com/tom-2810/dont-repeat-yourself-component-building-block/blob/dfd108d5e3044aa45aa88e92c196d9b89500ec82/src/routes/%5BwebsiteUID%5D/%5BurlUID%5D/%2Bpage.svelte#L15C5-L15C5