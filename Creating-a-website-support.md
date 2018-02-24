To create a website support, you can use this template script and make it working for your website

```JavaScript
/*
Get Metadata from an episode of your website with Anilist Scrobbler
(c) leonekmi 2017-2018
*/

function message() {
    // here you can use jQuery to initialize the message, e.g. 
    $('#somewhere').append('<div class="message">' + chrome.i18n.getMessage("appName") +' : <span id="anilist_scrobbler_notice">' + chrome.i18n.getMessage("starting") + '</span></div>')
    // Notice : the starting message (chrome.i18n.getMessage("starting")) must be in a element with id "anilist_scrobbler_notice" to be changed later
    return true;
}

function main() {
    // Here put a regex to identify if we are on the anime player page or in another page such as news or the homepage
    var regex = /https:\/\/www.animeyay.tv\/anime\/episode\/([a-zA-Z0-9-]+)\/([a-zA-Z0-9-]+)/;

    var isLoggedIn = false;
    chrome.storage.local.get('access_token', function(items) {
        if (typeof items['access_token'] == 'undefined') {
            isLoggedIn = false;
        } else {
            isLoggedIn = true;
        }
        if (isLoggedIn == true) {
            if (regex.test(document.documentURI)) {
                var series_title = $('.episode_title').text(); // you must obtain the episode title by searching in DOM or by another way.
                var episode_number = $('.episode_subtitle span span').text(); // same for the episode number
                initScrobble(series_title, episode_number, message); // then launch initScrobble helper with this 3 things
            }
        }
    });
}

$(window).on('load', function() {
    chrome.storage.sync.get({
        ignore_ay: false // change this with a 2 letters abbreviation of your website
    }, function(items) {
        if (items.ignore_ay == false) { // same here
            main();
        }
    });
});
```

Next, you must add an entry in settings to ignore this website and you can PR !