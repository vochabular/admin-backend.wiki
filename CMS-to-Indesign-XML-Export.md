# CMS to Indesign XML Export

Current InDesing files: https://drive.google.com/drive/folders/12Bibe5SpTl07HGRvS6ti61KCBicmET0b

XML to InDesing tests: https://drive.google.com/drive/folders/169KEzenI3YTHUOeBn-57qICAp7yxB2t5


Tags to use for XML export:

![](https://i.ibb.co/HYrMSXG/image-1.png)
![](https://i.ibb.co/ds95hdf/image.png)

* Initial export is done from CMS
* No import from CMS to Indesign
* If CMS content is changed and Indesign got the layout we need to merge the XML from the CMS and the XML from the Indesign. Merging is done by the CMS. For this, the XML from Indesign has to be provided to the CMS.
* When merging, content is always taken from the CMS (ground truth). XML tags are merged in this order: 1. Unknown tags are kept (these are custom tags from Indesign, we want to keep those). 2. Tag Changed in CMS (ie. DE to CH) => CMS is ground truth for standard tags.
* Merging is done by using id attributes on XML tags. Our CMS has to provide a UUID for every element to be exported. We can compare the UUIDs to detect changed ordering, changed tags to custom tags in Indesign etc.
* XML formatting is vital. Spaces in XML (also indention) leads to spaces in the Indesign XML. Also true for line breaks. Don't indent XML only use spaces and line breaks when defined by a CMS content creator.
* In Indesign you have to map Tags to "Formate" and "Formate" to Tags to make the import and export work.
* CMS should provide a direct link to every element in the edit view to make it easy to fix errors detected by the Indesign Team. Provide this link as an attribute for the XML tag.
* Use UTF-8 to keep "geschütztes Leer", "weicher Absatzumbruch" and "Trennungsgebot / verbot" special chars.
* Those special chars will be lost if the content in the CMS got changed for Tags containing such special chars. Not bad as those need to be reformated anyway.
* To import tables into Indesign, don't specify the width.

This diagram should give an intuition for how the import process should work:
![CMS XML Process](https://i.ibb.co/pf7zf6g/CMS-Process.png)