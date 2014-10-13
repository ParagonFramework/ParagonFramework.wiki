Passwords
---------------------------------------
| Environment |  Username | Password |
| ----------------- | ---------------- | -------------- |
| mysql | root | &ordm;1  |
| -&brvbar;- | pimcore | mysqlpimcore |
| pimcore | admin | pimcoreadmin |

> &ordm;1 No Password, but logon is only available through `mysql.exe` (mysql/bin/mysql.exe)

---

XAMP Config
---------------------------------------
 * Run `setup_xampp.bat` (PIMCoreStack/setup_xampp.bat)
 * Update `my.ini` (PIMCoreStack/mysql/bin/my.ini) to match the installation path (no driveletters)

---

PHPStorm Settings
---------------------------------------

 * File > Open Directory ... 
  + Select `ParagonFramework` (PIMCoreStack/htdocs/plugins/ParagonFramework) plugin folder

 * Settings > PHP
  + PHP language level: `5.5 (finally, generators, etc.)`
  + Add Include Path `pimcore` (PIMCoreStack/htdocs/pimcore)

 * Settings > Version Control > Git
  + Enter path for `git.exe` (PIMCoreStack\git\bin\git.exe)
  + SSH: `Built-in`

---

GIT Config
---------------------------------------

 * Commits
  + Replace Commit author like this pattern "john.doe <john.doe@students.fh-hagenberg.at>" in `workspace.xml` (PIMCoreStack\htdocs\plugins\ParagonFramework\.idea\workspace.xml)
    - eg. `stefan.atzlesberger &lt;stefan.atzlesberger@students.fh-hagenberg.at&gt;`
 * Please update your repo. config within the bash
    - `git remote rm origin`
    - `git remote add origin git@193.170.192.154:pimcore-org/ParagonFramework.git`

 * SSH Keys ( **_Obsolete_** )
  + Generate your ssh key within the `git-bash.bat` (PIMCoreStack\git-bash.bat)
  + Run ```ssh-keygen -t rsa -C "firstname.lastname@students.fh-hagenberg.at" -f "/C/Users/S1210307XXX/.ssh/id_rsa"```

> I've generated a bunch of SSH-Keys i'll hand it out on Thu. (27. Mar.)