#### Nexus connection problem to URL [https://oss.sonatype.org/ ]: 401 - Unauthorized

[JIRA Issue](https://issues.sonatype.org/browse/OSSRH-33456?focusedCommentId=424699&page=com.atlassian.jira.plugin.system.issuetabpanels%3Acomment-tabpanel#comment-424699) One thing to check is if you have any special characters in your password that might need to be escaped in your settings.xml. One way to see if that's the problem is to temporarily change your password to a simpler one.

---

#### No public key: Key with id: (adff18d60abf0188) was not able to be located on http://keys.gnupg.net:11371/;. Upload your public key and try the operation again.

OpenPGP Public Key Server
 * http://keys.gnupg.net:11371/
 * http://pgp.mit.edu/
 * https://hkps.pool.sks-keyservers.net/
 * http://keyserver.ubuntu.com/
