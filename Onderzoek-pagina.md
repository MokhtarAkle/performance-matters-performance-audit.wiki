# Gekozen website: [hva.nl](https://www.hva.nl/)
  
![image](https://user-images.githubusercontent.com/45001009/234525666-59bbab65-3b69-4fa8-8465-4d87d825fe1a.png)

# Largest Contentful Paint (LCP)

## Uitleg
De LCP is een methode die gebruik maakt van de render time van het grootste gevonden image of text element. De genomen tijd wordt gemeten vanaf het begin van het laden van de pagina. Er zijn maar een paar elementen die meegenomen worden voor deze methode, namelijk de volgende:

* `<img>` elementen
* `<image>` elementen in een <svg> element
* `<video>` elementen met een [poster foto](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/video#attributes) (de poster foto laadtijd wordt gebruikt)
* Een element met een background image dat wordt geladen als een [url()](https://developer.mozilla.org/docs/Web/CSS/url()) functie (in plaats van [CSS gradient](https://developer.mozilla.org/docs/Web/CSS/CSS_Images/Using_CSS_gradients))
* [Block-level](https://developer.mozilla.org/docs/Web/HTML/Block-level_elements) elementen met text nodes of andere inline-level text elementen children.
  
De grootte van het gekozen element wordt pver het algemeen gemeten gebaseerd op de grootte van het element in de viewport. Als de grootte van het element is veranderd van zijn meegegeven waarde, dan wordt de kleinste waarde genomen als meting.

## Resultaten 

### Baseline
![image](https://user-images.githubusercontent.com/45001009/232455010-299c1126-37d0-4e39-948d-3142129e72bc.png)
  
### User experience (Last 28 days)
![image](https://user-images.githubusercontent.com/45001009/233017307-144035bd-840c-46aa-8adc-aeea3ca33b82.png)
  
### Meting (Mobile)
![image](https://user-images.githubusercontent.com/45001009/233017589-0f92e51a-9236-4738-b76c-9d55a42a3a83.png)

## Verbeteringen

### Reduce unused JavaScript
Reduce unused JavaScript and defer loading scripts until they are required to decrease bytes consumed by network activity.  
  
### Eliminate render-blocking resources
Resources are blocking the first paint of your page. Consider delivering critical JS/CSS inline and deferring all non-critical JS/styles.
  
### Reduce unused CSS
Reduce unused rules from stylesheets and defer CSS not used for above-the-fold content to decrease bytes consumed by network activity. 
  
### Minify JavaScript
Minifying JavaScript files can reduce payload sizes and script parse time
  
### Ensure text remains visible during webfont load
Leverage the font-display CSS feature to ensure text is user-visible while webfonts are loading.
  
### Avoid chaining critical requests
The Critical Request Chains below show you what resources are loaded with a high priority. Consider reducing the length of chains, reducing the download size of resources, or deferring the download of unnecessary resources to improve page load.
  
# Cumulative Layout Shift (CLS)
  
## Uitleg
CLS is een meting van de grootste collectie aan _layout shift scores_ die gegenereerd worden door **onverwachte** layout shifts. Een layout shift is het evenement dat plaatsneemt op het moment dat een element van positie veranderd tussen frames, oftewel beweegt. Een verzameling van deze layout shifts in een korte tijd wordt een session window genoemd en de session window met de hoogste layout shift score wordt gebruikt als CLS meting. De layout shift score wordt toegewezen gebaseerd op de hoeveelheid beweging.
  
## Resultaten 

### Baseline
![image](https://user-images.githubusercontent.com/45001009/233022175-a9a24115-9e90-4698-8734-8a118e1bfcba.png)

### User experience (Last 28 days)
![image](https://user-images.githubusercontent.com/45001009/233022943-af233764-d7db-494b-8256-b8c024a7bcf7.png)
  
### Meting (Mobile)
![image](https://user-images.githubusercontent.com/45001009/233022999-6e122e69-204f-4336-86ab-3cd732c9f0b8.png)
    
## Verbeteringen
  
### Image elements do not have explicit width and height
Set an explicit width and height on image elements to reduce layout shifts and improve CLS

### Avoid large layout shifts
These DOM elements contribute most to the CLS of the page.  
![image](https://user-images.githubusercontent.com/45001009/233023439-2e4a5720-b45d-479d-8e1b-b41696324dbc.png)
# First Contentful Paint (FCP)

## Uitleg
FCP is een meting van de genomen tijd tussen het starten van de pagina en het inladen van het eerste deel van de site. Het kan elk deel van de site zijn maar de meting neemt alleen de volgende elementen mee:

* text
* images (including background images)
* `<svg>` elements
* non-white `<canvas>` elements
  
## Resultaten 

### Baseline
![image](https://user-images.githubusercontent.com/45001009/233025180-7baf291d-ef8e-4ae9-9b8d-5465e5fa4bc5.png)
  
### User experience (Last 28 days)
![image](https://user-images.githubusercontent.com/45001009/233025391-3670f6af-428c-4491-b130-0fed2e65e4d2.png)
  
### Meting
![image](https://user-images.githubusercontent.com/45001009/233025541-84fc33aa-2a3e-48fc-92e4-aef94d90b9d3.png)
    
## Verbeteringen
  
### Eliminate render-blocking resources
Resources are blocking the first paint of your page. Consider delivering critical JS/CSS inline and deferring all non-critical JS/styles.
  
### Reduce unused CSS
Reduce unused rules from stylesheets and defer CSS not used for above-the-fold content to decrease bytes consumed by network activity. 
   
### Ensure text remains visible during webfont load
Leverage the font-display CSS feature to ensure text is user-visible while webfonts are loading.
  
### Avoid chaining critical requests
The Critical Request Chains below show you what resources are loaded with a high priority. Consider reducing the length of chains, reducing the download size of resources, or deferring the download of unnecessary resources to improve page load.
  
# Speed Index (SI)

## Uitleg
SI is een meting van de genomen tijd tussen het starten van de pagina en het eerste visueel waarneembaar element. Deze score wordt gemeten door een video te nemen van de pagina tijdens het laden en de frames te tellen tussen de start en het eerste visuele element. Er wordt dan gebruik gemaakt van de [Speedline Node.JS module](https://github.com/paulirish/speedline) om een Speed Index te genereren.
   
## Resultaten 

### Baseline
![image](https://user-images.githubusercontent.com/45001009/233027570-6eb6f29b-9dca-48ba-afbc-9ba61adce6d8.png)
  
### Meting
![image](https://user-images.githubusercontent.com/45001009/233027949-1bc914fb-4484-44d7-a668-75c5dacad389.png)
    
## Verbeteringen

### Ensure text remains visible during webfont load
Leverage the font-display CSS feature to ensure text is user-visible while webfonts are loading.
  
# Total Blocking Time (TBT)

## Uitleg
TBT is een meting van de totale tijd waarin de gebruiker van een website geblokkeerd wordt van interactie. Dit wordt gemeten door de _blocking_ gedeeltes van alle _long tasks_ te meten en deze op te tellen. Een long task is een taak of evenement die meer dan 50ms duurt. Het blocking gedeelte hiervan is alle genomen tijd na de 50ms. Als een taak bijvoorbeeld 70ms nodig heeft om uit te voeren, dan is het blocking gedeelte dus 20ms.
  
## Resultaten 

### Baseline
![image](https://user-images.githubusercontent.com/45001009/233030912-5a31f7d0-f276-4035-94af-972ffa6e4842.png)
  
### Meting
![image](https://user-images.githubusercontent.com/45001009/233031014-e5fab5ad-5105-40b1-9a1c-1244b86f5a2b.png)
  
## Verbeteringen

### Unnecessary JavaScript loading, parsing, or execution
While analyzing your code in the Performance panel you might discover that the main thread is doing work that isn't really necessary to load the page. [Reducing JavaScript payloads with code splitting](https://web.dev/reduce-javascript-payloads-with-code-splitting/), [removing unused code](https://web.dev/remove-unused-code/), or [efficiently loading third-party JavaScript](https://web.dev/efficiently-load-third-party-javascript/) should improve your TBT score.
  
### Inefficient JavaScript statements
For example, after analyzing your code in the Performance panel, suppose you see a call to `document.querySelectorAll('a')` that returns 2000 nodes. Refactoring your code to use a more specific selector that only returns 10 nodes should improve your TBT score.

## Reflectie en gebruik

Door dit onderzoek te doen heb ik voor het eerst informatie over de performance van een site en hoe ik deze kan verbeteren. Voor deze deeltaak was het een mysterie waarom een pagina slomer of sneller was buiten de hoeveelheid javascript of ongeoptimaliseerde code. Door te leren wat precies een effect heeft kan ik in toekomstige projecten rekening houden met dit vanaf het begin. Dit bestaat bijvoorbeeld uit altijd een width en height meegeven aan een image, proberen gebruik te maken van webp en avif wanneer mogelijk en het aanbieden van meerdere formaten voor media. Uiteraard zal niet alles perfect zijn maar omdat ik nu weet dat deze tool bestaat, kan ik in de toekomst tijdens de testfase van een product focussen op de performance en deze verbeteren voor inlevering.