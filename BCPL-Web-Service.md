## Deployment Process (test)

1. Build the project in **release** mode.
1. Publish the project in **release** mode to a local folder. 
1. Select all published files and copy (Control-C) them.
1. RDP into the testservices host machine (contact NSU if you don't know the machine name).
1. Paste (Control-V) the files into the application folder.
1. Open IIS, and recycle the application pool.

## Deployment Process (production)

1. Build the project in **production** mode.
1. Publish the project in **production** mode to a local folder. 
1. Select all published files and copy (Control-C) them.
1. RDP into the testservices host machine (contact NSU if you don't know the machine name).
1. Paste (Control-V) the files into the application folder.
1. Notify NSU the files from the test site are ready to deploy to production. They'll handle it from there.