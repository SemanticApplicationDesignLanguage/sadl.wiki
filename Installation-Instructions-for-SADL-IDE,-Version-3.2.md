Last revised 06/20/2018. Send questions and comments to [A. W. Crapo](mailto:crapo@research.ge.com).

***

1. If not already installed, install Java 1.8 from http://www.java.com  (Java 1.8 required!). (See [How to check Java Version](http://sadl.sourceforge.net/sadlv2release.html#CheckJavaVersion).)
2. Download and install Eclipse Kepler (Eclipse Standard 4.3.x) from http://www.eclipse.org/downloads/ . (Note: if unable to install the SADL update in the next step due to missing requirements, install "Eclipse IDE for Java and DSL Developers", which will include the Xtext dependencies which are most likely the problem. Note also that Eclipse Neon has been found to work fine by some users.)
3. Download the SADL V3 installation ZIP file from https://github.com/crapo/sadlos2/releases.
4. Start Eclipse Kepler, go to Help -> Install New Software. Click on Add... to create a new update site. Then click on Archive and browse to the ZIP file downloaded in step 3. Click OK to install SADL. Select all features, accept the license agreement, confirm installation and restart.
5. Note that the Eclipse workspace path must NOT have any spaces or other non-URL compatible characters. If needed, switch to a different workspace on a valid (Unix-compatible) path (File -> Switch Workspace).
