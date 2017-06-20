Step 1. Install OpenLDAP.
```
$ sudo apt-get install slapd ldap-utils
```
Step 2. Setup OpenLADP Server
```
$ sudo dpkg-reconfigure slapd

Omit OpenLDAP server configuration? No
DNS domain name: superjaff.blog.tw
Organization name: superjaff.blog.tw
Administrator password: *******
Confirm password: *******
Database backend to use: HDB
Do you want the database to be removed when slapd is purged? No
Move old database? Yes
Allow LDAPv2 protocol? No

$ sudo vi /etc/ldap/ldap.conf

BASE dc=superjaff,dc=blog,dc=tw
URI ldap://192.168.1.10

$ sudo ldapsearch -x

# extended LDIF
#
# LDAPv3
# base <dc=superjaff,dc=blog,dc=tw> (default) with scope subtree
# filter: (objectclass=*)
# requesting: ALL
#

# superjaff.blog.tw
dn: dc=superjaff,dc=blog,dc=tw
objectClass: top
objectClass: dcObject
objectClass: organization
o: superjaff.blog.tw
dc: superjaff

# admin, superjaff.blog.tw
dn: cn=admin,dc=superjaff,dc=blog,dc=tw
objectClass: simpleSecurityObject
objectClass: organizationalRole
cn: admin
description: LDAP administrator

# search result
search: 2
result: 0 Success

# numResponses: 3
# numEntries: 2
```
Step 3. Create people and group
```
$ vi ou.ldif

dn: ou=People,dc=superjaff,dc=blog,dc=tw
ou: People
objectClass: organizationalUnit

dn: ou=Group,dc=superjaff,dc=blog,dc=tw
ou: Group
objectClass: organizationalUnit

$ sudo systemctl stop slapd.service
$ sudo slapadd -c -v -l ou.ldif
$ sudo systemctl start slapd.service

added: "ou=People,dc=superjaff,dc=blog,dc=tw" (00000003)
added: "ou=Group,dc=suerpjaff,dc=blog,dc=tw" (00000004)
_#################### 100.00% eta   none elapsed            none fast!
Closing DB...

$ ldapsearch -x ou=people
$ ldapsearch -x ou=group 
```
***
Reference List:
* [Ubuntu Linux 安裝 LDAP Server](https://blog.gtwang.org/linux/ubuntu-ldap-server/)
* [Ubuntu 15.04 - LDAP 架設](http://yangjren.blogspot.tw/2016/03/ubuntu-1504-ldap.html)