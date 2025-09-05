Some notes on the process

*The first site we used ended up not working after a few weeks, so NW found another option: https://iiif2pdf.crossasia.org


*TAEP GLOCs identify distinct, but related material by adding a "1" or an "a" to the GLOC, i.e. X104OE and X104OE1. When combining PDFs in Adobe, the PDF with the "1" would be merged before the PDF without the "1", even though the file order in the folder had the "1" after. Therefore, check the order of the combined PDF. I've manually changed the order so that X104OE would appear before X1040E1. 

IIIF > PDF (created: 20250530)
  Been doing this for a few months, Ben first identified possibility
  Process: Using an already created website/source, add manifest link to box, click Generate PDF. Do this for each item in an item set. 
  Pro: Metadata automatically downloaded into PDF as intro target page, for each item. 
  Cons: Not always stable - started with http://pdiiif.jbaiter.de (seems to be leader in this) but unexpectedly stopped working for me; Nicole found https://iiif2pdf.crossasia.org which has been working well, but did have some trouble with it today so looked around for more. Found another that worked but didn't inlcude the intro metadata, just the images, which may be fine in some circumstances but we already have hundreds with the metadata. https://iiif2pdf.crossasia.org started working again so back on track, but fingers crossed it stays stable.
  *Was scale to fitting each PDF, today realized that, becasue we don't need each individual item PDF really, combine all first and then scale to fit the combined PDF. Add external Target Pages after. 
update 20250604: crossasia.org working well again, going quicker with the combine PDF and theeeennn scale to fit. much better.