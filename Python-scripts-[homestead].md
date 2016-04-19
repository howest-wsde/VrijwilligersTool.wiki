## run_all.py
```
#!/usr/bin/env python2

import os

os.system("sudo python fix_nginx.py")
os.system("sudo python mysql_filler.py")
os.system("python install_java_and_run_es.py")
os.system("cd VrijwilligersTool")
```

## fix_nginx.py
```
#!/usr/bin/env python2

import os

fileToSearch = "/etc/nginx/sites-enabled/stage.dev"

textToSearch_index = "index index.html index.htm index.php;"
textToReplace_index = "index app_dev.php;"

textToSearch_location = "try_files $uri $uri/ /index.php?$query_string;"
textToReplace_location = "try_files $uri $uri/ /app_dev.php?$args;"

filedata = None
with open(fileToSearch, 'r') as file:
    filedata = file.read()
    print("==>finished reading file")

filedata = filedata.\
    replace(textToSearch_index, textToReplace_index).\
    replace(textToSearch_location, textToReplace_location)
print("==>finished replacing data")

with open(fileToSearch, 'w') as file:
    file.write(filedata)
    print("==>finished writing file")

os.system("sudo service nginx restart")
```

## mysql_filler.py
```
#!/usr/bin/env python2

print("==>running filler")

query = "";
with open('db.sql', 'r') as file:
    query = file.read()

import subprocess

proc = subprocess.Popen(["mysql", "--user=%s" % "homestead", "--password=%s" % "secret", "homestead"],
                        stdin=subprocess.PIPE,
                        stdout=subprocess.PIPE)
out, err = proc.communicate(query)

print("==>database filled")
```

## install_java_and_run_es.py
```
#!/usr/bin/env python2

import os

# takes a while..
os.system("sudo apt update")
os.system("sudo apt --assume-yes install default-jre")
os.system("elasticsearch-2.2.0/bin/elasticsearch &")
```