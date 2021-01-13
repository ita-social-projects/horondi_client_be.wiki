# Welcome to the horondi_client_be wiki!
***
## It is our guide how to start the project:
## Step 1: Clone repository
* `git clone` https://github.com/ita-social-projects/horondi_client_be.git
* `git checkout development` (checkout to development branch)
* `git checkout -b features` (create your working branch)
## Step 2: Setup packages
* `npm install` (run in terminal to install all dependencies)
## Step 3: Setup environment
* create `.env` file in the root of `horondi-client-fe` folder and paste in it the whole content from `.env.example` file.
* Change next values in “.env” file**:
> 1. `MAIL_USER`=Pass here your email!
> 2. `MAIL_PASS`=Pass here your email password!
> 3. `SENDGRID_API_KEY`=Pass here your own sendgrid APIkey!
> 4. `CURRENCY_API_URL`=Edit this URL and pass your own app_id into it!
> 5. `PAYMENT_SECRET`=Pass here your own fondy secret!
> 6. `PAYMENT_MERCHANT_ID`=Pass here your own fondy merchant id!
> 7. `NOVA_POSHTA_API_KEY`= Pass here your own nova poshta API key!
> 8. `REACT_APP_GOOGLE_CLIENT_ID`=Pass here your own google API key! 

## Step 4: Run project
* `npm start` (run in terminal to run our project)**
***

### **How to get API keys for contributing
* SENDGRID_API_KEY:
> 1. Sign-up into sign-up page on [sendgrid website](https://signup.sendgrid.com/)
> 2. Fill required information at next `Tell Us About Yourself` page
> 3. Log-in to sendgrid website:
> 4. Go to api-keys [setting page](https://app.sendgrid.com/settings/api_keys)
> 5. Push `Create API-Key` button
> 6. In opened `Create API Key box` fill `API Key Name` and select `Full access` radio-button in `API Key Permissions` then push `Create and view`
> 7. Voila, the API Key is on the screen, copy it and paste to `.env` file as SENDGRID_API_KEY value
* CURRENCY_API_URL:
> 1. Sign-up free account in sign-up page on [openexchangerates website](https://openexchangerates.org/signup/free)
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
> 1. 
> 1.
> 1.
# Welcome to the horondi_client_be wiki!
***
## It is our guide how to start the project:
## Step 1: Clone repository
* `git clone` https://github.com/ita-social-projects/horondi_client_be.git
* `git checkout development` (checkout to development branch)
* `git checkout -b features` (create your working branch)
## Step 2: Setup packages
* `npm install` (run in terminal to install all dependencies)
## Step 3: Setup environment
* create `.env` file in the root of `horondi-client-fe` folder and paste in it the whole content from `.env.example` file.
* Change next values in “.env” file**:
> 1. `MAIL_USER`=Pass here your email!
> 2. `MAIL_PASS`=Pass here your email password!
> 3. `SENDGRID_API_KEY`=Pass here your own sendgrid APIkey!
> 4. `CURRENCY_API_URL`=Edit this URL and pass your own app_id into it!
> 5. `PAYMENT_SECRET`=Pass here your own fondy secret!
> 6. `PAYMENT_MERCHANT_ID`=Pass here your own fondy merchant id!
> 7. `NOVA_POSHTA_API_KEY`= Pass here your own nova poshta API key!
> 8. `REACT_APP_GOOGLE_CLIENT_ID`=Pass here your own google API key! 

## Step 4: Run project
* `npm start` (run in terminal to run our project)**
***

### **How to get API keys for contributing
* SENDGRID_API_KEY:
> 1. Sign-up into sign-up page on [sendgrid website](https://signup.sendgrid.com/)
> 2. Fill required information at next `Tell Us About Yourself` page
> 3. Log-in to sendgrid website:
> 4. Go to api-keys [setting page](https://app.sendgrid.com/settings/api_keys)
> 5. Push `Create API-Key` button
> 6. In opened `Create API Key box` fill `API Key Name` and select `Full access` radio-button in `API Key Permissions` then push `Create and view`
> 7. Voila, the API Key is on the screen, copy it and paste to `.env` file as SENDGRID_API_KEY value
* CURRENCY_API_URL:
> 1. Sign-up free account in sign-up page on [openexchangerates website](https://openexchangerates.org/signup/free)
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
> 1. Sign-in to google developers console [website](https://console.developers.google.com/)
> 2. Go to settings page:
> 3. Push “Select a project” button and than “NEW PROJECT” button 
> 4. Fill “Project name” and push “Create” button
> 5. Goto OAuth setting page “OAuth consent screen”
> 6. Create new OAuth in your new project
> 7. In the next `Edit app registration` screen, fill requirement fields
> 8. At the next `Scopes` stage just push `SAVE AND CONTINUE` button
> 9. Add next `Test users` stage add users, that allows to login to app.
> 10. Push button  `+ ADD USERS`  and fill emails that allows to login to the app.
> 11. Copy `Your Client ID` value and paste it to `.env` file as value of `REACT_APP_GOOGLE_CLIENT_ID`