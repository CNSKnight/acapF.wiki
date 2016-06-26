## Tooling

Throughout this workflow you will need:
- A Googl Developers login and access to the console app https://console.developers.google.com/
- A Googl For Work Account and access to the admin app https://admin.google.com/AdminHome

## Background

Web development and data interfaces have gotten more and more standardized and secure, but **not** less confusing.  Google's API's and It's `For Work interfaces are no exception. "I'm just say'n..."

My assimilation into Googledom includes three Gmail/Inbox accounts. One is my original e-comm, sign-up-for-stuff, email-my-mom account. The other two are Google for Work accounts - One primary and one general GFW User. Some GFW setups presumably have dozens+ Users w/various roles - not super important, but fyi.

Additionally, I have several defined *domains*, each with *alias's* (sub.domains in my case).
Each user then has several account *alias's* - based on one or more of the domains. Consider:

| tbc | tbc | tbc | tbc |

While email generally is not on the service list of my "wheelhouse", I've had a system for some time for mailing out from my websites built in acapF. It was a good system where a visitor would get an east-to-reply-to email sent to them from the website admin, and the website admin account would get an easy-to-reply-to email coming from the visitor. All good until moving to Google for Work Gmail accounts AND then Gmail rolling up onto [XOAUTH2](https://developers.google.com/gmail/xoauth2_protocol). Basically with the Gmail API and this protocol, every mail needs to **come from a registered gmail user (or alias)**. The net is that for every inquiry form a website, I now get two mails in my **sent** folder? More on this later.

## Attribution

This tut will draw heavily from [Using Gmail with XOAUTH2](https://github.com/PHPMailer/PHPMailer/wiki/Using-Gmail-with-XOAUTH2) which I followed to work out this configuration setup, but a number of points were different due to developer console changes or just plain confusing in a Google for Work accounts context. Another PHPMailer tut [Gmail XOAUTH2 Using Google API Client](https://github.com/PHPMailer/PHPMailer/wiki/Gmail-XOAUTH2-Using-Google-API-Client) exist with an alternate library stup for accessing the *reset token*. Use them in concert with this, which will focus on a GFW workflow with the League Provider libraries.

Start with a new or existing Google API **Project**. [Read this!](https://developers.google.com/identity/sign-in/web/devconsole-project) to understand why and how and whether/when you need a **new** project.

## Notes
Use a browser with all but the Google Developer Account **OR** only the GFW Admin Account logged in.  Things will quickly become frustrating with multiple Google accounts authenticated in the same browser.

Don't confuse the **Service Account ID** *(loooong@email.address)* with the **OAuth 2.0 client IDs** *(numeric string)*. The Service Account ID will not be used.

Don't confuse Service account clients *(has no secret)* with application-type client *(has ID and Secret)*. 

- Dagwood menu on upper left
  - IAM and ADMIN
    - Project (create or use existing from drop-down on upper right)
  - Nothing else to do here

- Dagwood menu on upper left
  - API Manager
    - Gmail API (enable this and others APIs as needed)
    - Credentials (create OAuth ID as Web App, named: MyProj OAUTH SMTP Out)
    - Copy credentials into code

## My PHPMailer Setup

This second snippet below features acapF Setups™ constants defined with these example values:

```
-tbc-
```

```
    static function setupMailer(stdClass $mailInfo) {
        $mailer = self::getMailer();
        
        if (CLNT_SMTP_AUTH_TYPE == 'XOAUTH2') {
            // @see examples/gmail_xoauth.phps
            
            $mailer->SMTPDebug = (acapApp::isDevUser() ? 2 : 0);
            $mailer->Debugoutput = 'html';
            $mailer->IsSMTP();
            $mailer->Host = CLNT_SMTP_HOST_SERVER;
            $mailer->Port = CLNT_SMTP_HOST_PORT;
            $mailer->AuthType = CLNT_SMTP_AUTH_TYPE;
            $mailer->oauthUserEmail = CLNT_SMTP_OAUTH_USER_EMAIL;
            $mailer->oauthClientId = CLNT_SMTP_USERNAME;
            $mailer->oauthClientSecret = CLNT_SMTP_PASSWD;
            $mailer->oauthRefreshToken = CLNT_SMTP_OAUTH_REFRESH_TOKEN;
            
            $mailer->SMTPSecure = 'tls';
            $mailer->SMTPAuth = true;
        } else {
          // do another kind of setup
        }
    // continue addressing and sending message
    }
```

current update - some request to internal (to GFW accounts) failing if sent from the To: and From: are the same
...working on it

-tbc-