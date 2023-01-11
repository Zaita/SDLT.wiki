Let's firstly cover why I am interested in keeping the project alive. After leaving the New Zealand Transport Agency, I thought that I would be finished with the SDLT. I had completed designs for version 3, but had no considerations for implementing it again. But when discussing it with my new employer, the engineering team pushed to have it implemented, and honestly it aligned very well with our ISO27001 certification roadmap. We implemented the SDLT and achieved ISO27001 certification using it. The SDLT was even called out as a key strength in our ISO27001 certification audit report. 

**So why has it now been forked?**

The TLDR is that the New Zealand Transport Agency took the project offline, and despite many attempts to engage or communicate with them, they have been completely unwilling to have any form of dialogue. Even after providing them with all the background information necessary, and potential options they preferred not to engage. There was no other choice than to fork the project.

The longer version of the story is that the NZTA has lost a bunch of very good security and information technology staff who were pushing modern security practices (automation, zero trust, devsecops etc). These people were instrumental in supporting, pushing and managing the SDLT. With the departure of these people, the NZTA culture has changed significantly.

In August 2022, with the release of SDLTv3.5, the NZTA without notice to the open source users or external stakeholders took the SDLT code bases offline. This caused significant impact to the other organisations using the SDLT, as the source of their updates, security fixes and code for deployments was now gone. 

Since August 2022, I have attempted many times to engage the NZTA for a discussion on the future of the SDLT. This has fallen on deaf ears with either no response, or meetings booked that would be cancelled at the last minute. The NZTA has been unwilling to engage in any form of dialogue around the future of the SDLT, and has shown absolutely no consideration for the other users of the SDLT. 

In December 2022, I provided the NZTA with an options paper that would allow them to provide a response on their plans for the future of the SDLT. Again, they decided not to engage or respond. Because of this, the only option remaining was to fork the project. 

The project has now been forked from the NZTA and the master repositories now reside at [https://github.com/Zaita/SDLT](https://github.com/Zaita/SDLT). While this is definitely the last option I would have liked, the NZTA have been impossible to deal with.

The project will continue under the same BSD license, with some code fixes and features already been pushed to these repositories.
