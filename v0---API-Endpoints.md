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

    // Sample response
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
