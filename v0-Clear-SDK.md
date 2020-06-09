# Clear SDK 

Clear's SDK follows the requirements for our vision to make an integration as simple and easy as possible. It functions as an encapsulation layer for the API, hence all of its functions can be replicated by you if needed.

The functionality is provided via independent functions that don't depend on any state and are [Promise-based](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise). 

## API Key 

## Integration guide

Include the SDK file in your front-end along with [Axios](https://github.com/axios/axios), which is the sole dependency. 

        <script src="https://unpkg.com/axios/dist/axios.min.js"></script>
        <script type = "text/javascript" src="http://sdk.clearhq.ai/clear_v0.js"></script>

## Email Score

Function

    requestEmailScore(apiKey, emailAddress, apiVersion = "0")

Parameters

    apikey -> String // Your API Key

    emailAddress -> String // The email address you want to score

    apiVersion -> String // The API version you want to use. By default it's calling version 0.

Return

An object containing the attributes returned by the API response. Look at the [API specification](https://github.com/clearcredit/clear_sdk/wiki/v0---API-Endpoints) for the exact details. 

Example

    	var emailScoreBtn = document.getElementById('retrieve_email_score')

	emailScoreBtn.addEventListener('mousedown', () => {
		var emailAddress = document.getElementById('email_address_input').value
		
		requestEmailScore(apiKey, emailAddress).then( (result) => {
			document.getElementById('email_score').value = result.clear_email_score		
		})
	}, false)


## Instant Score

Function

    requestInstantScore(apiKey, emailAddress, apiVersion = "0")

Parameters

    apikey -> String // Your API Key

    emailAddress -> String // The email address you want to score

    apiVersion -> String // The API version you want to use. By default it's calling version 0.

Return

An object containing the attributes returned by the API response. Look at the [API specification](https://github.com/clearcredit/clear_sdk/wiki/v0---API-Endpoints) for the exact details. 

Example

    	var emailScoreBtn = document.getElementById('retrieve_email_score')

	emailScoreBtn.addEventListener('mousedown', () => {
		var emailAddress = document.getElementById('email_address_input').value
		
		requestEmailScore(apiKey, emailAddress).then( (result) => {
			document.getElementById('email_score').value = result.clear_email_score		
		})
	}, false)