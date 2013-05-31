## Cache Busting
Add a random string, such as the date, to the request URL so that it doesn't get cached by the browser.

    var randomJunk = new Date().getTime();
    url += '&randomJunk='+randomJunk;


## Checking the AJAX request
Add, and then check for, beginning and end tokens.

It's quite common the request contains warnings or output from other extensions. For example an other plugin that's not working properly or a server that's throwing warnings at raw html output (I encountered them both). By checking for a unique beginning and end token and removing the other data you will solve this issue. Nicholas uses this code, I suggest to use different unique characters:

    // Protect from unauthorized access
    defined('_JEXEC') or die();

    @ob_end_clean();
    echo '###'.json_encode($this->retarray).'###';
    jexit();

In the Javascript this is checked and removed.