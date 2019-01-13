Before starting with this section, make sure you've [properly set up the server](https://github.com/hewiefreeman/GopherGameServer/wiki/SQL-Features#set-up) and have a TLS/SSL connection established to the server when connecting clients.

## Creating accounts
With the proper server settings in place and an initialized database, clients can create accounts with the `signup()` function:

    gopherClient.signup("bob", "password", null);

This will add an account to the database with the User name "bob", and password "password". The third parameter are the [custom account info columns](https://github.com/hewiefreeman/GopherGameServer/wiki/SQL-Features#custom-account-info) you wish to be set when signing a client up for an account. The third (custom account info columns) parameter must be an object where the keys are the names of **existing** columns, and the values are the information to store in that column. For example, say we've established two custom account info columns, `email` and `dob`:

    gopherClient.signup("bob", "password", {email: "client@example.com", dob: "6-18-1992"});

Now, when we want to know if the sign up went well or something went wrong, we can use the `events.signup` listener:

    gopherClient.addEventListener(gopherClient.events.signup, clientSignup);
    
    function clientSignup(success, error){
        if(!success){
            console.log("Error: [ID - "+error.id+"], [Message - '"+error.m+"']");
        }else{
            console.log("Successfully created account!");
        }
    }

## Login
A client cannot login with SQL features enabled on the server unless they have an account, or are logging in as a guest. Once a client has created their account, they can supply their User name and password to `login()`:

    gopherClient.login("bob", "password", false, false, null);

This will log the client in under the User name "bob", using the password "password". The last parameter are the [custom account info columns](https://github.com/hewiefreeman/GopherGameServer/wiki/SQL-Features#custom-account-info) you wish to be set when logging a client in. The last (custom account info columns) parameter must be an object where the keys are the names of **existing** columns, and the values are optional information to use in your server callbacks. For example, say we've established two custom account info columns, `email` and `dob`:

    gopherClient.login("bob", "password", false, false, {email: "client@example.com", dob: "6-18-1992"});

### Custom login column
If you have a [custom account info column set as the login column](https://github.com/hewiefreeman/GopherGameServer/wiki/SQL-Features#logging-in-with-an-accountinfocolumn), you can instead pass the value for that column you wish to find the account for. For example, say we have the two custom account info columns, `email` and `dob` mentioned above. We set the custom login column as the `email` column, and now clients would enter their email as the login parameter:

    gopherClient.login("client@example.com", "password", false, false, null);

The server will look for the account associated with the email "client@example.com" on the `email` custom account info column, and log the user "bob" in (assuming they supplied the right password).

