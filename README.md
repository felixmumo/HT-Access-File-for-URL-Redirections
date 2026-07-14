Dummy .htaccess Redirect Configuration
Overview

This package contains a sample .htaccess configuration file for an Apache web server.

The configuration demonstrates how to:

Redirect old website URLs to new URLs using 301 permanent redirects.
Remove index.php from website URLs.
Remove .php extensions from public URLs.
Internally load PHP files when clean URLs are requested.
Use a custom 404.php error page.
Example Redirects

The sample configuration contains the following dummy redirects:

/old-resources/ → /resources
/about-old/ → /about-us
/old-contact/ → /contact
/news-archive/ → /news
/our-team-old/ → /our-team
Installation
Download the provided .txt file.
Open the file using a text editor such as Notepad.
Rename the file from dummy-htaccess.txt to .htaccess.
Upload the .htaccess file to your website root directory, such as public_html.
Test each redirect using your web browser.
Important

The URLs included in this file are dummy examples only. Replace them with the actual old and new URL paths for your website.

Always create a backup of your existing .htaccess file before replacing or modifying it.

Example

An old URL:

https://example.com/old-resources/

Can be permanently redirected to:

https://example.com/resources

Using:

RewriteRule ^old-resources/?$ /resources [R=301,L]

Requirements

This configuration requires:

An Apache web server.
The mod_rewrite module enabled.
Permission to use .htaccess files.
Troubleshooting

If the website displays an Internal Server Error (HTTP 500) after uploading the .htaccess file:

Restore your previous .htaccess file.
Check the server error logs.
Confirm that mod_rewrite is enabled.
Verify that the hosting server allows .htaccess overrides.
Disclaimer

This configuration is provided as a demonstration using dummy URLs and should be tested before being used on a production website.
