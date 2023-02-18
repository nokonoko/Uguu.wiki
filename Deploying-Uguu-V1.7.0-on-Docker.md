### Requirements

* Docker CE
* NodeJS
* Make (usually included in build-essential)


### Clone the repo
`git clone https://github.com/nokonoko/uguu .`


### Templates
The templates are located in `src/templates` and can be edited to your liking.


### Configuration
This file is located at `src/config.json`

* `pages` what pages to compile from the templates.
* `DEBUG` shows errors beyond the "servers error" message, should only be enabled for debugging and not in production.
* `max_upload_size` default is 128, the max file size which an user can upload in MB.
* `expireTime` e.g 24 (as in 24 hours), set this to match your expire time.
* `siteName` the name of your site, e.g SuperKawaiiHost. This will appear in the browser title and on several places on the website. If you changed the expire time remember to change that here as well.
* `subTitle` site subtitle.
* `DOMAIN` the domain to your site e.g SuperKawaiiHost.com.
* `FILE_DOMAIN` the domain of the subdomain serving the uploaded files, e.g a.superkawaiihost.com.
* `abuseContact` the email dedicated to receive abuse reports, this can be the same as infoContact if you want. Make sure it's a valid email or else you run the risk of getting into trouble from your server provider.
* `infoContact` the email dedicated to receive general email from users.
* `ServerCountryLocation` the country your server is located in, this is related to abuse/DMCA since it often depends on local laws.
* `SiteMetaInfo` a description of your site, search engines show this data in searches for your site.
* `ToolsDesc` some text added to the tools page to inform users about the need to modify the existing tools. You can change this to whatever you want.
* `donationBanner` true/false depending if you want to compile the donation banner.
* `paypalUrl` the URL to your Paypal donation page. This can be ignored if the donations banner isn't enabled, or if you don't want to enable that method of donating.
* `bitcoinAddress` your BTC address for donations. This can be ignored if the donations banner isn't enabled. or if you don't want to enable that method of donating.
* `flattrUrl` your Flattr donation URL. This can be ignored if the donations banner isn't enabled. or if you don't want to enable that method of donating.
* `kofiUrl` your Ko-Fi donation URL. This can be ignored if the donations banner isn't enabled. or if you don't want to enable that method of donating.
* `malwareBanner` true/false depending if you want to compile the malware banner.
* `DB_MODE` set this to sqlite.
* `DB_PATH` set this to /var/www/db/uguuDB.sq3.
* `DB_USER` leave this as NULL if you are using SQLite.
* `DB_PASS` leave this as NULL if you are using SQLite.
* `LOG_IP` default is false seeing as Uguu is made to be privacy aware, if you want you can turn this on and the IP of the uploaded file will be stored in the DB.
* `ANTI_DUPE` default is false, if enabled a file already uploaded won't be uploaded again and instead the existing file url will be returned.
* `BLACKLIST_DB` true/false depending if you want to activate file blacklist filtering.
* `FILTER_MODE` default is true and recommended so extension and MIME blocking is active.
* `RATE_LIMIT` true/false for upload rate limit.
* `RATE_LIMIT_TIMEOUT` in seconds for rate limit timeout, e.g 60.
* `RATE_LIMIT_FILES` max files allowed to be uploaded within that rate limit timeout, e.g 100.
* `FILES_ROOT` set this to /var/www/files/.
* `FILES_RETRIES` maximum number of tries to regenerate filename in case an existing one already exists, this is highly unlikely and even if it does 15 tries is more than enough.
* `NAME_LENGTH` the length of the new filename, default is 8, this can be increased or decreased however setting too low makes it easier to brute force a list of uploaded files or increases the chances of the filename already existing in the DB.
* `ID_CHARSET` the characters that will be used to randomly generate a new filename, just leave this as it is.
* `BLOCKED_EXTENSIONS` is a list of the blocked file extensions, these can not be uploaded. It's recommended to keep the defaults since they are commonly used by malicious actors to spread malware via file sharing services. You may remove or add extensions to this list.
* `BLOCKED_MIME` this is a list of blocked MIME types, a MIME identifies what kind of format a file is since you can save an executable file as a .jpg, it's recommended that blocked extensions match MIME types. You may remove or add MIME types to this list.


### Installation
1. Navigate to the Uguu folder base path, e.g `/home/john/uguu-1.7.0/`
2. Run `npm install`
3. Run `make build-container`
4. Run `make run-container`

The container should now be starting up and fetching the certificates for the domains you specified in `config.json` using the values `DOMAIN` and `FILE_DOMAIN`, make sure Docker can bind to port 80 and 443 on your host and that those ports are accessible from the internet and that the domains you specified are pointed to the WAN IP of the host.

### Uninstall or rebuilding
* `make remove-container` stops and removes the container.
* `make purge-containers` removes all containers and images.
* `make build-container` and `make run-container` to rebuild after removing the container.
