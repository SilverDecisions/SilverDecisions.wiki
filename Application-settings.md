[**<** Back to **Actions supported by application**](https://github.com/bkamins/SilverDecisions/wiki/Actions-supported-by-application)

# Language selection
Currently SilverDecisions is available in 2 languages: English and Polish. Language might be selected on the application [home page](http://www.silverdecisions.pl/).


# Settings panel overview

When you click `SETTINGS` button in the top right corner the following options are available:
- In `General` section font family and size as well as number format locale might be changed by typing values to suitable boxes. Try typing 'Arial black' to *font family* box and '9px' to *font size* box. See, the text on the tree has changed. *Number format locale* requires typing the *language tag* to adjust a desirable format. *Font weight* and *font size* might be changed by selecting one of the options from the context menu. 
- In the next two sections the `Payoff number format`and `Probability number format` may be adjusted, including *number style*, *fractions digits* or *color*. For payoffs you can additionally change *grouping separators* and *currency* options including the way currency is displayed (symbol/code/name). Probability numbers may be displayed as decimals or percentages in different size or color.
- `Node` part enables setting different graphical options for different nodes: decision ones, chance ones and terminal ones. Moreover, unique stroke width and color can be also adjusted for all the nodes on the optimal path.
- In `Edge` section analogous modifications can be made.
- `Diagram title` section includes the font, margin and subtitle options.
- `Other` options allow you to control how the tree is repainted (their main use is on system/browser configurations that have problems with correct handling of JavaScript repaint events)


# Choosing language locale for number formatting
In SilverDecisions number formatting is being configured by the choice of locales. More specifically 
[Intl](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl#Locale_negotiation) object is used by the web browser to format numbers with a given locale. 
A full [reference for available locales](https://tools.ietf.org/html/rfc5646) and hence we provide a table below for your convenience

COUNTRY | LANGUAGE TAG | SAMPLE FORMATTING
:--------|:-------------:|:-------------:
United States (default setting) | `en` | 2,121,000.25
Germany | `de` | 2 121 000,25 
France | `fr` | 2 122 000,25
Ireland | `en-IE` | 2,121,000.25
Italy | `it` | 2.121.000,25
Netherlands | `nl`| 2.121.000,25
Russian Federation | `ru` | 2 121 000,25
Poland | `pl` | 2 121 000,25
United Kingdom | `en-UK` | 2,121,000.25

Please note that currency formatting must be configure independently of the chosen language tag. 
Moreover, *number format locale* settings refer only to text format displayed on the tree graph. In the left panel a dot `.` is an expected decimal separator regardless chosen standard locales.   

# Floating text
Notes on the diagram can be made in floating text boxes, which may be added by selecting an appropriate option from the left-click context menu. Text can span multiple lines by pressing <kbd>enter</kbd> and the text box can be placed anywhere in the canvas. Note, that text field can be selected only by clicking on it (region selection is not supported as well as it is not possible to select nodes AND text fields). Moreover, copy/paste of text fields is not supported too.

# Settings panel
##General
- **Font family**: typeface that will be applied to the text (on the diagram and in title/subtitle), *sans-serif* by default
- **Font size**: size of the whole text on the diagram, *12px* by default
- **Font weight**: 4 options may be chosen from the context menu: *normal* (default), *bold*, *lighter* and *bolder*
- **Font style**: 3 options may be chosen from the context menu: *normal (default), *italic* and *oblique*
- **Number format locale**: to adjust a given language format, *language tag* must be used - *en* is defaulted   

##Payoff number format
- **Style**: *currency* (default) or *decimal* can be chosen
- **Currency display**: currency *symbol* (default), *code* or *name* can be chosen
- **Currency**: a specified currency may be set by typing the currency code, *USD* by default (other typical currency codes are e.g.: *EUR*, *JPY*, *RUB*, *PLN*); display of currency symbol depends on chosen language locale
- **Minimum fraction digits**: can be changed by typing the value or by clicking on the spinner on the right, *0* by default
- **Maximum fraction digits**: can be changed by typing the value or by clicking on the spinner on the right, *2* by default
- **Use grouping separators**: to remove the thousands separators just uncheck the box  

##Probability number format
- **Style**: *decimal* (default) or *percent* may be chosen from the context menu
- **Minimum fraction digits**: can be changed by typing the value or by clicking on the spinner on the right, *2* by default
- **Maximum fraction digits**: can be changed by typing the value or by clicking on the spinner on the right, *3* by default
- **Font size**: probability number font size may be set in [em unit](https://en.wikipedia.org/wiki/Em_(typography)), *1em* by default
- **Color**: probability number color can be chosen by clicking on the color stripe, *blue* by default

##Node
- **Stroke width**: stroke width settings for all the nodes that do not lay on an optimal path, *1px* by default
- **Optimal**
  - Stroke width: stroke width settings for all the nodes that belong to an optimal path, *1.5px* by default 
  - Color: color settings for all the nodes' strokes that belong to an optimal path, *green* by default
- **Label**
  - Label font size: labels font size settings for all the nodes in [em unit](https://en.wikipedia.org/wiki/Em_(typography)), *1em* by default
  - Label color: nodes' labels color, *black* by default
- **Payoff**
  - Font size: payoff font size settings for all the nodes' in [em unit](https://en.wikipedia.org/wiki/Em_(typography)), *1em* by default
  - Color:  font color for positive payoffs in nodes, *green* by default
  - Negative color: font color for negative payoffs in nodes, *red* by default
- **Decision node**
  - Fill color: fill color for decision nodes, *red* by default
  - Stroke color: stroke color for decision nodes, *brown* by default. Note that stroke color for optimal path might differ in the accordance with *optimal node* settings
  - Selected fill color: fill color for selected decision nodes, *dark red* by default
- **Chance node**
  - Fill color: fill color for chance nodes, *yellow* by default
  - Stroke color: stroke color for chance nodes, *dark green* by default. Note that stroke color for optimal path might differ in the accordance with *optimal node* settings
  - Selected fill color: fill color for selected chance nodes, *dark yellow* by default
- **Terminal node**
  - Fill color: fill color for terminal nodes, *light green* by default
  - Stroke color: stroke color for terminal nodes, black by default. Note that stroke color for optimal path might differ in the accordance with *optimal node* settings
  - Selected fill color: fill color for selected terminal nodes, *dark green* by default
  - Payoff
    - Font size: font size for terminal nodes' payoffs in [em unit](https://en.wikipedia.org/wiki/Em_(typography)), *1em* by default
    - Color:  font color for positive payoffs in terminal nodes, *black* by default.
    - Negative color: font color for negative payoffs in nodes, *red* by default.

##Edge
- **Color**: color for all the edges, *black* by default. Note that optimal edges' color might be different
- **Stroke width**: edge width settings, *1.5* by default. Note that optimal edges' width might be different
- **Optimal**
  - Stroke width: optimal edges width settings, *2.4* by default
  - Color: optimal edges color settings, *green* by default   
- **Selected**
  - Stroke width: selected edges width settings, *2.4* by default
  - Color: selected edges color settings, *blue* by default
- **Label**
  - Font size: font size for edges' labels in [em unit](https://en.wikipedia.org/wiki/Em_(typography)), *1em* by default
  - Color: color for edges' labels, *black* by default
- **Payoff**
  - Font size: font size for edges' payoffs in [em unit](https://en.wikipedia.org/wiki/Em_(typography)), *1em* by default
  - Color: color for positive edges' payoffs, *black* by default
  - Negative color: color for negative edges' payoffs, *red* by default

##Diagram title
- **Font size**: title font size, *16px* by default
- **Font weight**: 4 options may be chosen from the context menu: *normal*, *bold* (default), *lighter* and *bolder*
- **Font style**: 3 options may be chosen from the context menu: *normal* (default), *italic* and *oblique*
- **Color**: title color, black by default
- **Margin**
  - Top: top margin settings, *15* by default
  - Bottom: bottom margin settings, *10* by default
- **Subtitle (diagram description)**
  - Show: to hide diagram description just uncheck the box
  - Font size: subtitle font size, *12px* by default
  - Font weight: 4 options may be chosen from the context menu: *normal*, *bold* (default), *lighter* and *bolder*
  - Font style: 3 options may be chosen from the context menu: *normal* (default), *italic* and *oblique*
  - Color: subtitle color settings, *black* by default
  - Margin top: margin between a title and a subtitle, *5* by default

[**>** Move on to **Usage tricks and known issues**](https://github.com/bkamins/SilverDecisions/wiki/Usage-tricks-and-known-issues)

***
The project is developed at [Decision Support and Analysis Division](http://kolegia.sgh.waw.pl/pl/kae/struktura/ie/struktura/zwiad/Strony/default.aspx), [Warsaw School of Economics](http://www.sgh.waw.pl/en/Pages/default.aspx) as a part of [ROUTE-TO-PA Project](http://routetopa.eu/) that has received funding from the European Union’s Horizon 2020 research and innovation programme under grant agreement No 645860.
<p align = "center"><img src="http://routetopa.eu/wp-content/uploads/2015/06/LogoRtPA-150.png" height="85"> <img src="http://routetopa.eu/wp-content/uploads/2015/06/120x80xeu-flag.jpg.pagespeed.ic.1Y-bLkcGFb@2x.jpg">  </p>
