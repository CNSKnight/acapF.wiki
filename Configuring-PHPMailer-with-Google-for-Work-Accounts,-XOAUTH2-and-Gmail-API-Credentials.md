## Tooling

Throughout the tutorial you will need:
- A Googl Developers login and access to the console app https://console.developers.google.com/
- A Googl For Work Account and access to the admin app https://admin.google.com/AdminHome

## Background

I currently use three Gmail/Inbox accounts. One is my original e-comm, sign-up-for-stuff, email-my-mom account. The other two are Google for Work accounts - One primary and one general GFW User. Some GFW setups presumably have dozens+ Users w/various roles - not super important, but fyi.

Additionally, I have several defined *domains*, each with *alias's* (sub.domains in my case).
Each user then has several account *alias's* - based on one or more of the domains. Consider:

| tbc | tbc | tbc | tbc |

While email generally is not on the service list of my "wheelhouse", I've had a system for some time for mailing out from my websites built in acapF. It was a good system where a visitor would get an east-to-reply-to email sent to them from the website admin, and the website admin account would get an easy-to-reply-to email coming from the visitor. All good until moving to Google for Work Gmail accounts AND then Gmail rolling up onto [XOAUTH2](https://developers.google.com/gmail/xoauth2_protocol). Basically with the Gmail API and this protocol, every mail needs to **come from a registered gmail user (or alias)**. The net is that for every inquiry form a website, I now get two mails in my **sent** folder? More on this later.


