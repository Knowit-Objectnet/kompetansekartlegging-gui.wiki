# Creating new environment

NOTE: Creating a sandbox environment should only be done if necessary as the steps necessary are somewhat complicated.

- `amplify init`
- Use existing environment: No
- AWS profile: Yes
- Google Web Client ID and secret: Get from team-provider-info.json > dev > categories > auth > kompetansekartlegging > hostedUIProviderCreds
- `amplify push`
- Update Environment table ID:
	- Go to tables in [DynamoDB](https://eu-central-1.console.aws.amazon.com/dynamodb/home?region=eu-central-1#tables)
	- Find a table from your newly created env. Tables are named: TableType-generatedid-envname, and open this table.
	- Copy the string with the table's generated ID and envname, ie. "abc12356789-myenv"
	- Open helperfunctions.ts > getEnvTableID, and paste the value as return value.
- Authorize redirect URL:
	- Open [Google Developer Console](https://console.developers.google.com/)
	- Open Project "Kompetansekartlegging". If this cannot be found, access must be granted by asking drift.
	- Open Credentials > OAuth 2.0 Client IDs > Cognito
	- Add URI: copy one of the existing URI, and change the environment name to yours.
	- Save
- To make enviroment accessible by others: `git secret hide && git push`

If the environment is to be set up as a published frontend hosted by Amplify, a further step must be done:
- run `amplify auth update`
- "What do you want to do?": `Add/Edit signin and signout redirect URIs`
- "Which redirect signin URI do you want to edit?": Note the existing URIs, copy the link of one and change the environment name with yours.
- With none selected, click enter
- "Do you want to add redirect URIs?": Y
- "Enter your new redirect signin URI": Paste the edited link from earlier, and press enter.
- "Do you wish to add another URI?": N
- Repeat the same process for redirect signout URIs.
- Once all is done, remember to run `amplify push`

# Pulling changes to another environment

For the purposes of this example, imagine you are to pull changes from the `dev` environment into `master`.

In theory, and what is recommended from different sources online, the way to do this is to:
- `git checkout master`
- `amplify env checkout master`
- `git pull origin dev`
- `amplify push`

From experience, this tends to not work. (If crashing after attempting, use amplify pull to get back to working master)
The workflow that has worked is instead:
- `git checkout dev`
- `amplify env checkout master`
- `amplify push`
- `git checkout master`
- `git pull origin dev`
