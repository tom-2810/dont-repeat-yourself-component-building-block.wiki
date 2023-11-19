# Bread-crumbs

Ik heb geprobeerd om de bread-crumbs op te splitsen en dus eigenlijk maar 1 bread-crumb component te maken. Maar de bread-crumbs waren in eerste instantie op maat gemaakt voor zowel de partner lijst als de url lijst van die specifieke partner. Dus de partners titel zat achter `partner.titel`, terwijl de gebruikte titel in de lijst voor de urls achter `website.slug` zitten. Dit zorgt voor problemen binnen het component, aangezien de benodigde data telkens ergens anders vandaan gehaald moet worden. Om dit op te lossen heb ik gebruik gemaakt van de geïmporteerde Svelte componenten. Zo wilde ik een String meegeven die de juiste object key mee zou geven:

```js
<BreadCrumb items={partners.websites} title={"titel"} />
<BreadCrumb items={websites.urls} title={"slug"} />
```

Op zich een handige manier om de bread-crumbs in te stellen, maar verder in het proces stuitte ik op steeds meer problemen. De link van de url bread-crumb moet namelijk ook de url van de bijbehorende partner bevatten. Daar had ik dan weer een `root_link` voor gemaakt en met `item[title]` kon ik dan de juiste key ophalen. Terwijl ik hiermee bezig was merkte ik dat het instellen van het component, dus bijvoorbeeld met `title={"titel"}` best ingewikkeld kan worden. En aangezien Vervoerregio Amsterdam niet meer dan twee bread-crumbs, namelijk partner-url nodig heeft, stapte ik over op een andere manier.

De bread-crumbs kunnen namelijk prima in één component. Het bread-crumbs-component. Dit maakt de dev-experience ook beter en de code blijft er opgeruimd door.
# Responsive design