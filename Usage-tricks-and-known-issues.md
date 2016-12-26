[**<** Back to **Application settings**](https://github.com/bkamins/SilverDecisions/wiki/Application-settings)

# Mobile/Tablet support
SilverDecisions mobile/tablet functionality was tested on Chrome and it should work on it properly. 
Please mind the following functionality disparities between PC and mobile/tablet touch activities:
- **Long press** on the canvas: open context menu (corresponds to **double left-click**/**right click** on PC)
- **Double tapping** anywhere on the canvas/on the left panel/on the toolbar: zoom
- **Long press and move**: selection brush (corresponds to region selection)
- **Multitouch**: zoom. Please note, that when multitouch pinch is detected, selection brush gets disabled for a moment. Then it is possible to scroll or zoom the canvas.
- **Tap and move**: scrolling. Please note that paning/scrolling the canvas is possible only when selection brush is disabled. It is marked with pop-up warining in the top left corner of the canvas.

# Important note about saving files

**Note** that trees are saved in tree metadata with their layout mode and options. All the files are saved/exported to the default downloads repository set in your browser.

## File name
Saving diagram and export to PNG/SVG/PDF use default browser settings for saving files. The default saved file name format is `decisiontree@YYYY.MM.DD_HH.MM.SS.[JSON|PNG|SVG|PDF]`. If you want to change this name (_save as_ action) you have to adjust settings of your browser, e.g.:
- Google Chrome: go to *Settings/Advanced settings/Downloads section* - box `Ask where to save each file before downloading` must be checked
- Mozilla Firefox: go to *Options/General/Downloads section* and check the box `Always ask me where to save files` 
- Microsoft Edge: go to *Settings/Advanced settings/Downloads section* and check the box `Ask me what to do before each download`

The diagram name may be changed when `File download` dialog box appears after clicking on `save` button.

## PNG/SVG/PDF export format
- SVG is a recommended export format as it guarantees exactly the same image as seen in the browser and the fastest way of export. 
- PDF export is performed via [external converter](http://export.highcharts.com). It is not guaranteed that exported diagram looks exactly the same like in the browser: fonts which are **not** on PDF renderer server will be substituted by alternatives in exported PDF file.
- Export preserves selection: if the nodes or edges are selected at the time of exporting the diagram, they will also look like selected in the exported file. 


# Error control
- Parent nodes (decision nodes or chance nodes) without child nodes are marked with `!!`. This sign means, that the subsequent (child) nodes should be added.
- Chance nodes with probabilities which do not sum up to 1 are also marked with `!!`.
- Wrong number format: if the number in an input field is put in a wrong format (e.g. negative probability value or empty field left), red underline in input field appears, but no other error is shown globally. Note that after exiting the node edition dialog, the last correct value (the one before the error) is retained.
- Errors within settings panel are not signified at all. If one puts a wrong value in any of settings' fields, it is silently replaced by default value or last correct value. Therefore, before making any settings' changes, make sure they are correct.

# Selecting, copying and pasting the nodes
- It is possible to move the whole tree or any of its nodes by simply selecting them and moving the mouse coursor.
- To copy or paste the nodes you can use key shortcuts (`ctrl+c`/`ctrl+v`) or choose corresponding options from the right-click mouse context menu.
- Any selected node gets copied along with all its subsequent nodes. This means that by copying any parent node, a whole its subtree gets copied. 
- It is possible to copy and paste multiple disconnected subtrees.
- Any selected nodes or subtrees can be copied both to canvas (as single nodes/subtrees) or to diagram structure. To paste copied nodes to canvas just right-click anywhere on the canvas (nodes get deselected) and choose *paste* option from the left-click context menu. Please note that `ctr+v` key shortcut works only for pasting the nodes/subtrees to any part of the tree graph. To do it, just select an appropriate node and click *paste* or press `ctrl+v`. Copied subtree should be added to this node.

# Other tips & tricks
- By default the diagram has a `TREE` layout. It is recommended to construct and develop the tree in this layout. In turn `MANUAL` layout is preferred when final corrections are made.
- To add subsequent chance/decision nodes, one may right-click on the node and select a suitable option from the context menu or alternatively left-click on the node and use <kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>c</kbd> *for chance node* or <kbd>d</kbd> *for decision node* key shortcuts, what speeds up editing the tree.
- In the same way (by choosing a suitable option from the context menu or using key shortcuts) chance or decision nodes might be injected directly to the edge. To do so, a given edge must be *selected*. 
- `UNDO` and `REDO` toolbar actions are also recommended in tree edition.
- Diagram layout mode as well as layout parameters (e.g. margins) are saved in tree metadata.
- Note that not only standard colors are available in color palette settings

***
# Known issues
- Sometimes it is reported that the application has pauses in responsiveness under Internet Explorer; if the situation persists on your machine consider switching to other browser.
- Under some configurations (eg. Windows 7 and Internet Explorer 11) there is a problem with repainting of the tree; in such a case consider toggling options *Settings/Other/Disable animations* and *Settings/Other/Force full redraw of edges*; if the problem is not solved consider switching to other browser.
- Under Linux <kbd>Ctrl-Alt-T</kbd> shortcut may conflict with *open terminal*;
- Currently there are be some problems with application on iOS and OS X, we are working on fixing them

***
The project is developed at [Decision Support and Analysis Division](http://kolegia.sgh.waw.pl/pl/kae/struktura/ie/struktura/zwiad/Strony/default.aspx), [Warsaw School of Economics](http://www.sgh.waw.pl/en/Pages/default.aspx) as a part of [ROUTE-TO-PA Project](http://routetopa.eu/) that has received funding from the European Union’s Horizon 2020 research and innovation programme under grant agreement No 645860.
<p align = "center"><img src="http://routetopa.eu/wp-content/uploads/2015/06/LogoRtPA-150.png" height="85"> <img src="http://routetopa.eu/wp-content/uploads/2015/06/120x80xeu-flag.jpg.pagespeed.ic.1Y-bLkcGFb@2x.jpg">  </p>

