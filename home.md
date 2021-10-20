Ribbon2 is a new generation news messaging system based on old Ribbon System. It delivers similar concepts with completely new tech stack and features.

### Key features compared to old Ribbon:
* Docker support;
* High scability;
* Secure auth;
* Ability to create tree of directories for messages with transparent access control;
* Ability to post/edit/delete message in several directories;
* Flexible input/output system for several protocols (by now plain text and mail);
* Open API;

### Main modules
 * [Gateway module](Ribbon2-Gateway)
 * [Directory module](Ribbon2-Directory)
 * [Message module](Ribbon2-Messanger)
 * [Exchanger module](Ribbon2-Exchanger)

### IO modules
 * [Import for plain text](IO/Import-Plain)
 * [Import for mail messages](IO/Import-Mail)
 * [Export for plain text](IO/Export-Plain)
 * [Export for mail messages](IO/Export-Mail)

### API documentation
 * [Ribbon2 REST API](Ribbon2-REST-API)
 * [System chart of message flow](System-API-to-message-chart)

### Tech stack
System based on Spark Java (REST API provider) and other libs.

Source code of Ribbon2 system distributed under terms of the GNU LGPLv3 license.
