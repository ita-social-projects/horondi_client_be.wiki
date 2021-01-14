# Welcome to the horondi_client_be wiki!
***
## It is our guide how to start the project:
## Step 1: Clone repository
* `git clone https://github.com/ita-social-projects/horondi_client_be.git`
* `git checkout development` (checkout to development branch)
* `git checkout -b features` (create your working branch)
## Step 2: Setup packages
* `npm install` (run in terminal to install all dependencies)
## Step 3: Setup environment
* create `.env` file in the root of `horondi-client-be` folder and paste in it the whole content from `.env.example` file.
* Change next values in “.env” file:
> 1. `MAIL_USER`=Pass here your email!
> 2. `MAIL_PASS`=Pass here your email password!
> 3. `SENDGRID_API_KEY`=Pass here your own SendGrid API key!
> 4. `CURRENCY_API_URL`=Edit this URL and pass your own app_id into it!
> 5. `PAYMENT_SECRET`=Pass here your own fondy secret!
> 6. `PAYMENT_MERCHANT_ID`=Pass here your own fondy merchant id!
> 7. `NOVA_POSHTA_API_KEY`= Pass here your own nova poshta API key!
> 8. `REACT_APP_GOOGLE_CLIENT_ID`=Pass here your own Google Client ID URL! 

## Step 4: Run project
* launch Docker Desktop
* `npm run docker-db-start` (run in terminal to start database container)
*  ensure your container is running at Docker Desktop
* `npm run restore-db` (run in terminal to restore database. If you start a project firstly - you need to restore DB, **otherwise - skip this substep**)
* `npm run start` (run in terminal to start the project)
***

### How to get API keys for contributing*
* SENDGRID_API_KEY:
> 1. Sign-up into sign-up page on [SendGrid website](https://signup.sendgrid.com/)
> 2. Fill in the required information on the next “Tell Us About Yourself” page
> 3. Log-in to Sendgrid website:
> 4. Go to API-keys [setting page](https://app.sendgrid.com/settings/api_keys)
> 5. Push `Create API-Key` button
> 6. In opened `Create API Key box` fill `API Key Name` and select `Full access` radio-button in `API Key Permissions` then push `Create and view`
> 7. Voila, the API Key is on the screen, copy it and paste to `.env` file as SENDGRID_API_KEY value
* CURRENCY_API_URL:
> 1. Sign-up free account in sign-up page on [Openexchangerates website](https://openexchangerates.org/signup/free)
> 2. Go to [App ID page](https://openexchangerates.org/account/app-ids)
> 3. Copy current APP ID that is created automatically after signing-up
> 4. Copy it and paste in `.env` file instead `###YOUR_CURRENCY_API_KEY###` to `CURRENCY_API_URL` value.
* PAYMENT_SECRET and PAYMENT_MERCHANT_ID:
> 1. Sign-up in sign-up page on [fondy.io website](https://portal.fondy.eu/mportal/#/account/registration)
> 2. Go to [settings page](https://portal.fondy.eu/mportal/#/settings)
> 3. Tap on `Technical settings`(chemical bulb icon) of the test application that creates automatically after signing up.
> 4. Copy `Merchant ID:` value and pastе it to `.env` file as value of `PAYMENT_MERCHANT_ID`
> 5. Copy `Payment key:` value and pastе it to `.env` file as value of `PAYMENT_SECRET`
* NOVA_POSHTA_API_KEY:
> 1. Sign-up in sign-up page on [nova poshta website](https://new.novaposhta.ua/#/registration)
> 2. Go to [settings page](https://new.novaposhta.ua/#/1/settings/developers)
> 3. Create new API key using `СТВОРИТИ КЛЮЧІ` button
> 4. Copy your new key and paste in `.env` file as `NOVA_POSHTA_API_KEY` value
* REACT_APP_GOOGLE_CLIENT_ID:
> 1. Sign-in to Google developers console [website](https://console.developers.google.com/)
> 2. Push `Select a project` button and than `NEW PROJECT` button 
> 3. Fill `Project name` and push `Create` button
> 4. Go to `OAuth consent screen`
> 5. Create new OAuth consent in your new project in `OAuth consent screen`, select `External` in `User Type`
> 6. In the next `Edit app registration` screen, fill the required fields. Fill value - `http://localhost` in `Application home screen`
> 7. At the next `Scopes` stage just push the `SAVE AND CONTINUE` button. 
> 8. At the next `Test users` stage add users, that allow them to log-in to the app.
Push the `+ ADD USERS` button and fill emails that will be used to login into the app.
> 9. Next stage - `Summary` stage, now just push the `BACK TO DASHBOARD` button
> 10. The next step will be creating our OAuth client ID. Go to the `Credentials` menu, push the `CREATE CREDENTIALS` button, and select `OAuth client ID` in the dropdown menu
> 11. Choose `Web application` item in `Application type` menu fill `Name` field and add next URIs to your` Authorised JavaScript origins` and same URIs to `Authorized redirect URIs`:
> > * http://localhost 
> > * http://localhost:3000
> > * http://localhost:3001
> > * http://localhost:5000
> * Then push the `Create` button
> 12. At the next pop-up window copy `Your Client ID` value and paste it to `.env` file as value of `REACT_APP_GOOGLE_CLIENT_ID`
***
## *-Here you can find our [video guide](https://youtu.be/3gxUp1qXaBw) about how to get all `API-keys` and launch local environment