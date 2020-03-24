To use this extension add the following to LocalSettings.php

`require_once("$IP/extensions/CheckEmailAddressIsInWhiteList/CheckEmailAddressIsInWhiteList.php");`

`$wgCheckEmailAddressIsInWhiteListDomainSources = array(`

        `'type'  => CEASRC_FILE,`

        `'src'   => "/etc/mediawiki/Whitelistfile.txt"`

`);`

You may also wish to add:

`$wgEmailConfirmToEdit = true;`

The whitelistfile.txt should contain a list of domains, eg

`ac.uk`

`nhs.net`

`nhs.uk`

Subdomains are also allowed.  Hence in the above example liv.ac.uk would also be allowed