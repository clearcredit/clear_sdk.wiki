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
        httpHeaders: "text/html, */*; q=0.01 gzip, deflate, br en-US,en;q=0.5",
        plugins: "undefined",
        timezoneOffset: -120,
        timezone: "Europe/Berlin",
        screenSize: "1792x1120x24",
        systemFonts: "Andale Mono, Arial, Arial Black, Arial Hebrew, Arial Narrow, Arial Rounded MT Bold, Arial Unicode MS, Comic Sans MS, Courier, Courier New, Geneva, Georgia, Helvetica, Helvetica Neue, Impact, LUCIDA GRANDE, Microsoft Sans Serif, Monaco, Palatino, Tahoma, Times, Times New Roman, Trebuchet MS, Verdana, Wingdings, Wingdings 2, Wingdings 3 (via javascript)",
        cookiesEnabled: "Yes",
        language: "en-US",
        platform: "MacIntel",
        oscpu: "Intel Mac OS X 10.15" 
    }

Request Attributes:

* user_agent -> String: The browser's user agent. 
* email -> String: The users's email address.
* do_not_track -> String: The user enabled the **Do not track** option in her browser. Possible values are **yes** and **no**.
* httpHeaders -> String: The HTTP_Accept headers the user's browser emits, as specified in [RFC 2616](http://www.rfc.net/rfc2616.html#s14.36).
* plugins -> String: Any installed browser plugins. 
* timezoneOffset -> Int: The number of minutes the local timezone is offset from UTC.
* timezone -> String: The local timezone location as specified in the [tz database](https://en.wikipedia.org/wiki/Tz_database).
* screenSize -> String: The screen resolution and the color depth. The format is **width**x**height**x**colorDepth**, e.g. 1792x1120x24. 
* systemFonts -> String: The system fonts available to the browser. 
* cookiesEnabled -> String: Whether the user allows cookies or not. Possible values are **yes** and **no**. 
* language -> String: The system language, as specified by [ISO 639](https://www.iso.org/iso-639-language-codes.html). For instance en-US refers to American English.
* platform -> String: The system platform.
* oscpu -> The operating system and CPU architecture the browser is running on.

Response

    {
        credit_rate: "A",
        default_probability: 0.012,
        non_default_probability: 0.088,
        remarks: " "
     }

Response attributes:

* credit_rate -> String: The rating of the given device and email combination. 
* default_probability -> Float: The probability of default (PD) for the given assessment. 
* non_default_probability -> Float: The inverse PD, equal to 1 - PD. 
* remarks -> String: Additional information for the given assessment. 