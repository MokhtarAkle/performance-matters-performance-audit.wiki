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
  
## Resultaten 

### Baseline

## Verbeteringen
  
# First Contentful Paint (FCP)

## Uitleg
  
## Resultaten 

### Baseline
  
## Verbeteringen
  
# Speed Index (SI)

## Uitleg
  
## Resultaten 

### Baseline
  
## Verbeteringen
  
# Total Blocking Time (TBT)

## Uitleg
  
## Resultaten 

### Baseline
  
## Verbeteringen
 