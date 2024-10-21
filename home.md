Ribbon2 is a new generation news messaging system based on old Ribbon System. It delivers similar concepts with completely new tech stack and features.

### Key features compared to old Ribbon:
* Docker support;
* High scability;
* Secure auth;
* Ability to create tree of directories for messages with transparent access control;
* Ability to post/edit/delete message in several directories;
* Flexible input/output system for several protocols;
* Swagger API docs;

### Main modules
 * [Gateway module](Ribbon2-Gateway)
 * [Directory module](Ribbon2-Directory)
 * [Message module](Ribbon2-Messanger)
 * [Exchanger module](Ribbon2-Exchanger)
 * [UIX module](Ribbon2-UIX)

### IO modules
 * [Import for plain text](IO/Import-Plain)
 * [Import for mail messages](IO/Import-Mail)
 * [Import for RSS news feed](IO/Import-RSS)
 * [Import bot for Telegram](IO/Import-Telegram)
 * [Export for plain text](IO/Export-Plain)
 * [Export for mail messages](IO/Export-Mail)

### API documentation
 * [Ribbon2 REST API](Ribbon2-REST-API)
 * [System chart of message flow](System-API-to-message-chart)

### Tech stack
System based on Javalin (REST API provider) and other libs.

Source code of Ribbon2 system distributed under terms of the GNU LGPLv3 license.
