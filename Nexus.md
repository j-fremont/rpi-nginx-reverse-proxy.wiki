### Installation d'un dépôt Nexus sur un Raspberry

Voir http://bhamail.github.io/pinexus/nexussetup.html.

Et https://github.com/sonatype-nexus-community/nexus-repository-installer.

1. Copy the Apt configuration file: sonatype-community.list to your /etc/apt/sources.list.d/ directory.

2. Download the public GPG signing key and add the key to your apt sources keyring:

```
$ wget https://repo.sonatype.com/repository/community-hosted/pki/deb-gpg/DEB-GPG-KEY-Sonatype.asc
$ sudo apt-key add DEB-GPG-KEY-Sonatype.asc
```

3. Install the application via apt-get.

```
$ sudo apt-get update && sudo apt-get install nexus-repository-manager
```

Modifier nexus.vmoptions, pour un Rapspberry Pi 3 :

```
-Xms350M
-Xmx350M
-XX:MaxDirectMemorySize=350M
```

Lancer le nexus-repository-manager :

```
$ sudo service nexus-repository-manager start
```

Erreurs dans /opt/sonatype/sonatype-work/nexus3/log/jvm.log (dependency failed). Le service est actif mais rien sur http://192.168.1.10:8081/.

```
$ sudo systemctl status nexus-repository-manager
```





