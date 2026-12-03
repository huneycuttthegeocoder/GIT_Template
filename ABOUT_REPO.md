This repo is a template for creating all other repos

Please rename main or master branch to PROD
```git
$ git branch -m <master/main> PROD
```

Development 
 - should be a clone of Production as name of version 

```git
$ git clone -b <existing version> https://remoteurl <New name of folder, same as version name>

```

 - Branches should look like this
``` text
 --PROD
 ----ProjectName_V#
 ------V#_Working
 ```

 Production
 - should be the final Product
 - Always stay on PROD branch
 - Branches should look like this

```text
 --PROD
 ----ProjectName_V#
 ----ProjectName_V#
 ----ProjectName_V#
 ```