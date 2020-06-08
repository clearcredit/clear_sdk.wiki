# API Endpoints

Clear's products are exposed from a singular endpoint per product and have been developed with easy of integration, use and simplicity in mind. 

The current version's (v0) products can be reached from the following URLs. 

**Email Score**

    https://api.clearhq.ai/email-score/v0/score

**Instant Score**

    https://api.clearhq.ai/instant-score/v0/score

## Specification

**Email Score**

Root URL: 

    https://api.clearhq.ai/email-score/v0/score

Method: 

    GET

Parameters:

    email: String

The email address to be scored. 

Request Body: 

    {}

Response:

    {
        "clear_email_score": 551,
        "lexicographical_score": 2,
        "address_valid_format": "valid",
        "temp_mail_provider": false,
        "address_is_real_name": true,
        "address_gibberish": false,
        "address_deliverable": true,
        "spam_activity": false,
        "valid_server_records": true,
        "domain_blacklisted": []
    }

Response Attributes:

* clear_email_score -> Int: The actual email score indicating the level of risk when transacting with the person owning the email address. It ranges from 0 to 1000. For more details on how to interpret it please contact us, hi@clearhq.ai is a good place to start.

* lexicographical_score -> Int: An indicator of the lexicographical structure of the email address. It can have 4 distinct values which are: 

0: No lexicographical structure, the email address components are noise. 
1: High entropy and low levels of lexicographical structure.
2: Medium entropy and significant lexicographical structure. 
3: Low entropy and high lexicographical structure, a person can be weakly identified via the email address itself. 

* address_valid_format -> String: The given string is a valid email address as specified in [RFC 2822](https://tools.ietf.org/html/rfc2822). Possible returned valus are **valid** and **invalid**.

* temp_mail_provider -> Boolean: The address is using one of the 5.000 known temporary or disposable email providers. 

* address_is_real_name -> Boolean: The username section of the address seem to contain an actual person's name. 

* address_gibberish -> Boolean: The username section of the address is a random text string or not. 

* address_deliverable -> Boolean: The address exists and is reachable.

* spam_activity -> Boolean: The address has been used for spam activity. 

* valid_server_records -> Boolean: The MX records of the DNS server for the address' domain are valid and an actual email server has been identified. 

* domain_blacklisted -> []:String: The blacklists where the email address has been found. They can be lists with spammers, breached or collections of email addresses used for other illicit purposes. 


**Instant Score**

Root URL: 

    https://api.clearhq.ai/instant-score/v0/score

Method: 

    POST

Parameters:

    -

Request Body: 

    {
	user_agent: "Mozilla/5.0 (Macintosh; Intel Mac OS X 10.14; rv:74.0) Gecko/20100101 Firefox/74.0",
	email: "hi@clearhq.ai",
	do_not_track: "no",
        httpHeaders: ,
        plugins: ,
        timezoneOffset: ,
        timezone: ,
        screenSize: ,
        systemFonts: ,
        cookiesEnabled: ,
        language: ,
        platform: ,
        oscpu: 
    }

