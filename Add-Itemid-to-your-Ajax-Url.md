In Joomla, any URL request should contain an Itemid (the menu item). Otherwise you might get unexpected results like Error 404 (not Found).

Usually. JRoute takes care of that by using the active Itemid if none is specified. In case of a AJAX URL, you probably don't use SEF URLs (because they don't make sense there), and thus don't use JRoute. So you have to add the active Itemid yourself to the request.

Here is a sample how to accomplish this (e.g. code in mod_your_module.php):
<pre>
 $app = JFactory::getApplication(); 
 $menu    = $app->getMenu(); 
 $active  = $menu->getActive(); 
 if (isset($active))
   $itemID = $active->id;
 else
   $itemID = 0;
</pre> 
Your ajax url would then be:
<pre>
 $ajaxurl = "index.php?option=com_ajax&module=your_module&method=yourMethod&format=raw&Itemid=" . $itemID; 
</pre>
