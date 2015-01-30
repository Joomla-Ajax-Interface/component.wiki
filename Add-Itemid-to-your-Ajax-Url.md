In Joomla, any URL request should contain an Itemid (the menu item). Otherwise you might get unexpected results like Error 404 (not Found).

Usually. JRoute::_() takes care of that by using the active Itemid if none is specified. In case of a AJAX URL, you probably don't use SEF URLs (because they don't make sense there), and thus don't use JRoute::_(). So you have to add the active Itemid yourself to the request.

Here is a sample how to accomplish this (e.g. code in mod_your_module.php):

`$app = JFactory::getApplication();`
`$menu   = $app->getMenu();`
`$active   = $menu->getActive();`
`$itemID = $active->id;`

`$script = "jQuery.ajax({`
		`url : 'index.php?option=com_ajax&module=your_module&method=getData&format=raw&Itemid=" . $itemID . "',`
		`type : 'get',`
		`error: function (request, error, error_reason)  {`
		   `jQuery('#mydiv').html('<b>Ajax Error</b><br>Request Status: '+ request.status +' (' +error_reason + ')'); },`
		`success: function(data) {`
		   `jQuery('#mydiv').html( data); },`
		`async : true`
	`});";`
`$document->addScriptDeclaration($script);`