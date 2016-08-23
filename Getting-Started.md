## What You Need
* The **kiln-local-backup** script (get it from the Downloads tab, above)
* A [FogBugz Dev Hub](http://www.fogcreek.com/fogbugz/devhub) (aka Kiln) account
* A FogBugz API token, see [How to get an API token](http://help.fogcreek.com/8447/how-to-get-a-fogbugz-xml-api-token), or a Kiln [Access Token](http://help.fogcreek.com/8375/access-tokens-and-continuous-integration-servers)
* [Python](https://www.python.org/) 2.4 or higher (version 2.7 recommended)
  * If you are using Python 2.4 or 2.5, you also need [simplejson](http://pypi.python.org/pypi/simplejson/)

### Windows users also need:

Kiln Tools (from `http://[your kiln site]/Tools`)

### Linux/Mac OS X users also need

* [Mecurial](http://mercurial.selenic.com/) 1.3 or higher (if you have Hg repos in Kiln)
* [Git 2.9](https://git-scm.com/) or higher (if you have Git repos in Kiln)
* The KilnAuth Mercurial extension (from `http://[your kiln site]/Tools`)

---

## Installation

Simply copy the `kiln_local_backup.py` script to anywhere on your system. If using Linux/OS X a good location would be `/usr/local/bin`.

---

## Backing Up

All repositories are backed up to the directory you specify. For example, if you want to back up to C:\KilnBackups, run:

`python kiln-local-backup.py C:\KilnBackups`

You will be prompted for your API token and Kiln server name. If your credentials aren’t stored in KilnAuth, you’ll also be prompted for your password.

Your API token (or Access Token), server name, and KilnAuth credentials are saved, so you **won’t** have to enter them next time.

And that is all you need to know to make a basic backup.

Your first backup will take a while. Subsequent backups will go **much** faster.

When the backup is done, you’ll find a complete copy of all of your Kiln repositories in C:\KilnBackups, neatly arranged into subdirectories that mirror your Kiln Project/Group/Repository structure.

---

## Tell Me More…

To see the full syntax, with lots more options, type:

`python kiln-local-backup.py --help`

For answers to common questions, see the [FAQ](https://github.com/klm1/kiln-local-backup/wiki/FAQs).

To see some “recipes” for common scenarios, visit the [Recipes](https://github.com/klm1/kiln-local-backup/wiki/Recipes) page.